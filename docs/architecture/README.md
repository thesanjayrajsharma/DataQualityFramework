# Proposed architecture

This is a design, not an implemented system. One Spark rule engine serves batch datasets and Structured Streaming micro-batches. CLI callers can use any programming language; the engine processes Spark-accessible data.

```mermaid
flowchart TB
    caller[Pipeline in any language] -->|Launch Spark job| cli[CLI entry point]
    config[Versioned YAML / JSON configuration] --> validator[Configuration validator]
    validator --> cli
    validator --> picker[Rule picker: fixed approved registry]
    picker --> rules[Separate rule implementation files]
    cli -->|Batch mode| batch[Batch runner]
    cli -->|Streaming mode| stream[Structured Streaming runner]
    batchSource[(Tables / files)] --> batch
    streamSource[(Streaming source)] --> stream
    stream --> checkpoint[(Durable query checkpoint)]
    batch -->|Bounded DataFrame| engine[Shared Spark validation engine]
    stream -->|foreachBatch DataFrame + batch ID| engine
    rules -->|Failure expressions| engine
    engine -->|Rows + failure reasons| outputs[Retry-safe output coordinator]
    outputs --> reports[(Rule reports)]
    outputs --> quarantine[(Quarantined original rows)]
    outputs -->|After required writes succeed| status[(Run / micro-batch completion status)]
```

[Download the interactive HTML diagram](data-quality-architecture.html) and open it locally. It includes additional design notes and interactive viewer controls.

## Execution contracts

1. Validate configuration and referenced schema before evaluating data. Reject unknown rule names and invalid parameters.
2. Resolve supported rules through a fixed registry. Configuration cannot select arbitrary imports or executable Python.
3. Each row-level rule returns a boolean Spark expression: `true` means failure, including explicitly defined null behavior.
4. Attach all applicable failure reasons to each input row occurrence. Preserve identical source records rather than deduplicating them.
5. Write per-rule counts and quality status, plus failed rows with run identity and rule-version metadata.
6. Mark an attempt complete only after required outputs succeed. Quality failures may continue; execution and output errors propagate.

## Streaming contracts

- Initial design supports micro-batch execution through `foreachBatch`; continuous-processing mode is outside scope.
- Keep a durable checkpoint for each query and pin the rule configuration version at query startup.
- Writes must be idempotent for stable query/checkpoint identity plus micro-batch ID. Checkpointing alone does not make multiple output writes atomic.
- Preserve source record identifiers where available to support replay and investigation.
- Uniqueness across micro-batches and event-time window checks need explicit scope, state, lateness and finalization semantics. They are not provided by per-micro-batch row checks.
- Report and quarantine writes are separate unless the chosen storage explicitly supports a shared transaction.

## Data handling boundaries

- Quarantine does not delete or change source data and does not automatically filter downstream reads.
- A separate accepted-data output would require an explicit contract.
- Dataset-level failures, such as missing columns or low row counts, do not naturally identify individual rows to quarantine.
- Restrict quarantine access and retention; avoid logging raw data or credentials.

## Pending choices

The Spark runtime/version, source connectors, storage formats, deployment environment and latency requirements remain undecided.
