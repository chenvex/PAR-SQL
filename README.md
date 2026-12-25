# PAR

**Patch-Based SQL Optimization with Large Language Models**  
CUHK-Shenzhen · NLP Final Project

PAR aims to reduce SQL execution time while preserving query results. It represents a proposed optimization as a **patch** that specifies which lines of the original query to remove or add.

## How PAR works

1. The **Patch Generator** proposes edits to the original SQL query.
2. The **Constraint Aligner** reviews the proposed edits against the constraints of the original query and revises them when needed.

**PAR-P** uses prompting for both stages. **PAR-T** uses supervised fine-tuning (SFT) for the Patch Generator and combines SFT warmup with GRPO for the Constraint Aligner.

## Evaluate predictions

The repository includes [Effi-SQL benchmark examples](data/benchmark/effi-sql/). To evaluate predictions, [install the dependencies](SETUP.md#installation), [prepare the PostgreSQL databases](SETUP.md#database-assets), then follow the [evaluation guide](SETUP.md#evaluation).

| Prediction format | Evaluation setting |
| --- | --- |
| A patch to apply to the original query | `EVAL_SQL_MODE=patch` |
| A complete SQL query | `EVAL_SQL_MODE=end2end` |

## Train PAR-T

Prepare the [Patch Generator data](data/training/patch-generator/) and [Constraint Aligner data](data/training/correctness-aligner/). See the [training guide](par_sql/training/) for the SFT and GRPO commands. Training data, model weights and database dumps are supplied separately.
