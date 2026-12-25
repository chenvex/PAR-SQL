# PAR-SQL

**Patch-Based SQL Optimization with Large Language Models**  
CUHK-Shenzhen · NLP Final Project

The project studies how to make SQL queries faster while preserving their results. A Patch Generator proposes edits to a query. A Constraint Aligner checks whether the edits preserve the intended behavior.

## Getting started

Run commands from the repository root. Start with the [setup and usage guide](SETUP.md) for dependencies, model paths and PostgreSQL configuration.

| Task | Entry point |
| --- | --- |
| Inspect the benchmark | [Effi-SQL examples](data/benchmark/effi-sql/) |
| Prepare external data | [Training files](SETUP.md#training-and-benchmark-data) and [database assets](SETUP.md#database-assets) |
| Configure evaluation | [Evaluation settings](configs/eval.yaml) and [evaluation instructions](SETUP.md#evaluation) |
| Evaluate SQL predictions | [Evaluation launcher](scripts/run_eval.sh) |
| Train the models | [Training instructions](SETUP.md#training) and [SFT launcher](scripts/run_train_sft.sh) |

The repository includes benchmark examples. The `correctness-aligner` directory holds the Constraint Aligner warmup data. Training files, database dumps and model weights must be supplied separately.
