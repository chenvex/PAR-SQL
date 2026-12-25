# PAR-SQL

**Patch-Based SQL Optimization with Large Language Models**  
CUHK-Shenzhen · NLP Final Project

The project studies how to make SQL queries faster while preserving their results. A Patch Generator proposes edits to a query. A Constraint Aligner checks whether the edits preserve the intended behavior.

## Code and terminology

This course repository uses the Diff-SQL implementation. The report calls the alignment component the *Constraint Aligner*. The training files use the name `correctness-aligner`. The Python package retains its original name, `diff_sql`.

## Getting started

Run commands from the repository root. Start with the [original setup and usage guide](DIFF_SQL.md) for dependencies, model paths and PostgreSQL configuration.

| Task | Entry point |
| --- | --- |
| Inspect the benchmark | [Effi-SQL examples](data/benchmark/effi-sql/) |
| Prepare external data | [Training files](DIFF_SQL.md#huggingface-assets) and [database assets](DIFF_SQL.md#database-assets) |
| Configure evaluation | [Evaluation settings](configs/eval.yaml) and [evaluation instructions](DIFF_SQL.md#evaluation) |
| Evaluate SQL predictions | [Evaluation launcher](scripts/run_eval.sh) |
| Train the models | [Training instructions](DIFF_SQL.md#training) and [SFT launcher](scripts/run_train_sft.sh) |

The repository includes benchmark examples. Training files, database dumps and model weights must be supplied separately.
