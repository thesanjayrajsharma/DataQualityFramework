# Data Quality Framework

Design and directory scaffold for a configuration-driven PySpark and Spark SQL data quality framework, invoked through a CLI from pipelines written in any language.

**Status: architecture only. No validation engine, CLI, rules or streaming functionality has been implemented.**

## Architecture

- [Architecture overview and diagram](docs/architecture/README.md)
- [Interactive architecture HTML](docs/architecture/data-quality-architecture.html) — download and open locally; GitHub displays HTML as source rather than hosting the viewer.

## Directory structure

```text
DataQualityFramework/
├── docs/
│   └── architecture/
│       ├── README.md
│       └── data-quality-architecture.html
├── data_quality/
│   ├── configs/
│   ├── rules/
│   └── runners/
└── tests/
```

Empty directories contain `.gitkeep` placeholders so Git preserves them.

## Planned responsibilities

| Location | Responsibility |
| --- | --- |
| `data_quality/configs/` | Versioned batch and streaming rule configuration |
| `data_quality/rules/` | Rule implementations that return Spark failure expressions |
| `data_quality/runners/` | Separate batch and Structured Streaming micro-batch runners |
| `tests/` | Rule, configuration, orchestration and retry verification |
| `docs/architecture/` | Architecture diagrams and design decisions |

Planned modules inside `data_quality/`: `cli.py`, `rule_picker.py`, `engine.py`, `reporting.py` and `quarantine.py`. These files are intentionally not created until implementation is requested.

## Agreed scope

- A CLI interface callable from any language; data must be accessible to Spark.
- Separate configuration, fixed rule registry/picker and rule implementations.
- Shared validation for batch datasets and streaming micro-batches.
- Reports and quarantined original rows with all failure reasons.
- Quality failures can continue after required outputs succeed; execution failures propagate.
- Durable streaming checkpoints and retry-safe output writes.

## Decisions still required

Spark runtime/version, source connectors, output storage, batch sizes, latency targets, accepted-data output requirements, and semantics for windowed or cross-batch rules.
