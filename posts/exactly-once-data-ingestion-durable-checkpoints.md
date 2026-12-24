---
title: "Exactly-Once Data Ingestion: Why Durable Checkpoints Matter More Than Retries"
published: true
description: "A practical design for replay-safe ingestion using atomic checkpoints, stable event identities, idempotent writes and crash recovery."
tags:
  - architecture
  - dataengineering
  - distributedsystems
  - programming
---

A worker fetches 1,000 records from an upstream system, commits them to a database, and crashes just before saving its progress.

When it restarts, it fetches the same 1,000 records. The retry mechanism works perfectly. The destination now has duplicate data.

This is not a retry problem. It is a consistency problem.

The question I ask when reviewing an ingestion architecture is not simply, "Can the worker retry?" It is, **"After a crash at any instruction, can the worker prove what has been durably applied?"**

## Define exactly-once at the boundary

Exactly-once delivery and exactly-once effects are different things. A network cannot always tell a client whether a request succeeded when the response is lost.

For a database-backed ingestion pipeline, a more useful contract is:

- Each distinct source event changes the destination at most once.
- Every eligible event is eventually applied, assuming the source retains it and the system can recover.
- Progress never advances past an event whose required effect has not been committed.

The worker may receive and process the same event several times. What matters is that replay does not produce an additional durable effect.

This contract is scoped to the destination and the source assumptions. It does not magically extend to emails, webhooks or other external side effects.

## The checkpoint is a commit boundary

A checkpoint records the last contiguous source position successfully applied by a particular consumer.

A robust ingestion flow looks like this:

```text
Replayable source
      |
      v
Read events after durable checkpoint
      |
      v
Validate and normalize
      |
      v
+----------------------------------+
| Single destination transaction   |
| 1. Claim stable event identity   |
| 2. Apply destination change      |
| 3. Advance contiguous checkpoint|
+----------------------------------+
      |
      v
Commit, then acknowledge source
```

The checkpoint is not an arbitrary timestamp, a log message, or the index of a record in a worker's memory. It represents durable progress.

If destination writes and the checkpoint live in different transaction domains, committing one before the other leaves a failure window. Moving the same code into a retry loop does not close that window.

## A minimal transactional model

Suppose a source offers an ordered, replayable stream with stable event IDs and offsets per partition. The destination maintains two tables alongside its business data:

```sql
CREATE TABLE ingestion_checkpoint (
    consumer_id TEXT NOT NULL,
    partition_id TEXT NOT NULL,
    last_offset BIGINT NOT NULL,
    PRIMARY KEY (consumer_id, partition_id)
);

CREATE TABLE processed_event (
    consumer_id TEXT NOT NULL,
    partition_id TEXT NOT NULL,
    event_id TEXT NOT NULL,
    PRIMARY KEY (consumer_id, partition_id, event_id)
);
```

The names and types are illustrative. In this design, event IDs are unique and stable within a partition, and the checkpoint row is initialized to the source's starting position.

For each batch, the worker uses a transaction:

```text
BEGIN

lock checkpoint row for this partition
re-read current committed offset

for each event in the next contiguous range:
    insert event identity if absent
    if identity was inserted:
        apply event to destination tables

advance checkpoint to last applied contiguous offset

COMMIT

acknowledge committed progress to source, if supported
```

If validation fails or a destination operation fails, roll back. Do not move the checkpoint past that event merely because subsequent records were valid. If the business explicitly permits quarantining a record, persist that outcome and its reason under a defined policy inside the transaction before advancing.

This is intentionally pseudocode rather than a database-specific implementation. Unique constraints, row locks and transaction isolation must actually enforce the invariants. A read followed by an unprotected insert is not deduplication.

Also, an event identity is not automatically a business entity identity. Two updates to the same customer may be two separate events. Deduplicating by customer ID would discard legitimate changes.

## Walk through the failure windows

| Failure point | Durable state | Recovery |
| --- | --- | --- |
| Before transaction begins | Previous checkpoint | Fetch again |
| During destination writes | Uncommitted transaction | Roll back and replay |
| After commit, before source acknowledgement | Destination and checkpoint committed | Resume from durable progress; tolerate redelivery |
| After source acknowledgement | Destination and checkpoint committed | Continue |
| Commit response lost | Outcome unknown to worker | Re-read committed checkpoint and event identities |

A lost commit response is especially important. The client must not assume it failed just because it received an exception. Reconnect and reconcile against durable state.

The source acknowledgement is only a delivery optimization in this design. It must not allow the source to discard records before the destination transaction commits.

## Cursor-based APIs need a different treatment

Not every ingestion source exposes an ordered event log. Many APIs expose pages of mutable records.

An opaque page cursor may expire. Offset pagination can shift while records are inserted or deleted. A timestamp-only watermark may skip records sharing the same timestamp or late-arriving changes.

For these sources, I would prefer a documented change feed or snapshot cursor. Where the API supports it, a compound watermark such as `(updated_at, immutable_id)` can provide deterministic ordering for records with equal timestamps. It is still necessary to understand precision, late arrivals, updates during pagination and deletion semantics.

A bounded overlap window with idempotent upserts and periodic reconciliation can mitigate some limitations. It cannot establish a strict exactly-once contract if the upstream API does not expose all changes or retain a consistent history.

Be explicit about that limitation. A replay-safe snapshot synchronization pipeline is not necessarily an exactly-once event ingestion pipeline.

## External effects need their own contract

Imagine a committed ingestion event must also send a webhook. Sending it inside a database transaction does not make the HTTP request transactional.

A transactional outbox solves a narrower problem: store the business change and the intent to send the webhook in the same database transaction. A separate dispatcher reads committed outbox entries and retries delivery using a stable idempotency key.

This makes the intent durable. It does not guarantee exactly-once execution at the external service. That requires the receiver to honor the idempotency key or another equivalent reconciliation mechanism.

## Operational checks that matter

I would test these invariants before scaling the worker:

- Kill it after reading a batch, during writes, immediately after commit and before acknowledgement.
- Deliver a duplicate event both concurrently and after a restart.
- Run two workers against the same partition and verify progress cannot regress or jump over a gap.
- Simulate a lost database connection during commit and reconcile the outcome.
- Introduce an invalid record and verify the quarantine or retry policy cannot silently skip it.
- Replay the same source range and compare destination state with the result of a single uninterrupted run.
- Verify retention and replay assumptions against the maximum recovery window.

Track checkpoint age, source-to-destination lag, deduplication hits, failed batches, quarantined records and reconciliation mismatches. Retry counts alone tell you that the worker is busy, not that the destination is correct.

A partition lock or fenced lease must protect concurrent writers where multiple workers can own the same partition. A lease whose expiry is checked only by the worker is not sufficient if an old worker can still commit after a new owner takes over.

## The trade-off

Atomic batches simplify reasoning, but longer transactions increase lock duration and make recovery more expensive. Small batches reduce transaction time but add commit overhead. Deduplication records consume storage; pruning them is safe only when the system can prove older events cannot be replayed or otherwise duplicate effects.

Choose batch size and retention policies using measurements and source guarantees, not just throughput targets.

My preferred default is a small transactional batch, stable event identities, independent checkpoints per partition, and a recovery test suite that deliberately interrupts the pipeline around commits.

Retries help a pipeline survive transient failures. **Durable, atomic progress is what helps it survive them without silently corrupting data.**

## Further reading

- [Databricks: Zerobus persistent streams](https://docs.databricks.com/aws/en/ingestion/zerobus-persistent-streams) shows how a stream ID and durable offset let a client resume ingestion after a failure. This describes delivery to the target table, not guarantees for downstream side effects.
- [AWS: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) explains how to store the intent to send a message in the same transaction as the business update, and why consumers still need to handle duplicate delivery.

*AI assisted with drafting this article.*

---

## About the Author

I write about software architecture, AI, automation, and real-world engineering challenges.

Explore more of my work and technical insights at [sanukhan.dev](https://www.sanukhan.dev/).
