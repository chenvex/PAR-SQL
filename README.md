# PAR

**Patch-Based SQL Optimization with Large Language Models**  
CUHK-Shenzhen · NLP Final Project

PAR aims to reduce SQL execution time while preserving query results. It represents a proposed optimization as a **patch** that specifies which lines of the original query to remove or add.

1. The **Patch Generator** proposes edits to the original SQL query.
2. The **Constraint Aligner** reviews the proposed edits against the constraints of the original query and revises them when needed.

**PAR-P** uses prompting for both stages. **PAR-T** uses supervised fine-tuning (SFT) for the Patch Generator and combines SFT warmup with GRPO for the Constraint Aligner.

PAR supports patch and full-query evaluation on PostgreSQL using BIRD-Interact and TPC-H 3G. Run the commands below from the repository root.

## Repository Layout

```text
.
├── data/
│   ├── benchmark/effi-sql/         # Effi-SQL benchmark files
│   ├── training/                   # Training data placeholders
│   │   ├── patch-generator/
│   │   └── correctness-aligner/
│   └── databases/                  # local DB asset placeholders
│       ├── bird-interact-scale/
│       └── tpch-3g/
├── par_sql/
│   ├── evaluation/                 # PostgreSQL evaluator
│   └── training/                   # verl SFT / GRPO launch code
├── docker/
│   ├── compose/                    # Docker Compose files
│   ├── postgresql/                 # BIRD-Interact DB init script
│   └── tpch/                       # TPC-H PostgreSQL schema/import scripts
├── configs/
├── scripts/                        # user-facing commands
├── Dockerfile.postgresql
├── Dockerfile.so_eval
├── requirements.txt
└── README.md
```

## HuggingFace Assets

The [bundled benchmark](data/benchmark/effi-sql/) uses `eff-sql-pg.jsonl`. The Hugging Face release uses `effi-sql-pg.jsonl`. Set `EVAL_INPUT_FILE` to match the file you use.

Obtain the [Patch Generator](data/training/patch-generator/) and [Constraint Aligner](data/training/correctness-aligner/) training files from the project team. The examples below assume this directory layout under `/path/to/training-data`.

```text
patch-generator-training-dataset/
  train.parquet
  dev.parquet
correctness-aligner-training-dataset/
  train.parquet
  dev.parquet
```

The Effi-SQL benchmark is released at [birdsql/Effi-SQL](https://huggingface.co/datasets/birdsql/Effi-SQL):

```text
effi-sql-pg.jsonl
```

Place or symlink those files into the repository paths below:

```text
data/training/patch-generator/train.parquet
data/training/patch-generator/dev.parquet
data/training/correctness-aligner/train.parquet
data/training/correctness-aligner/dev.parquet
data/benchmark/effi-sql/effi-sql-pg.jsonl
```

Example:

```bash
ln -s /path/to/training-data/patch-generator-training-dataset/train.parquet data/training/patch-generator/train.parquet
ln -s /path/to/training-data/patch-generator-training-dataset/dev.parquet data/training/patch-generator/dev.parquet
ln -s /path/to/training-data/correctness-aligner-training-dataset/train.parquet data/training/correctness-aligner/train.parquet
ln -s /path/to/training-data/correctness-aligner-training-dataset/dev.parquet data/training/correctness-aligner/dev.parquet
ln -s /path/to/Effi-SQL/effi-sql-pg.jsonl data/benchmark/effi-sql/effi-sql-pg.jsonl
```

## Database Assets

Prepare the PostgreSQL scale BIRD-Interact table dumps here:

```text
data/databases/bird-interact-scale/table-dumps/
  polar_equipment_template/
  robot_fault_prediction_template/
  solar_panel_template/
```

Generate or place TPC-H 3G raw data here:

```text
data/databases/tpch-3g/raw/
  region.tbl
  nation.tbl
  supplier.tbl
  customer.tbl
  part.tbl
  partsupp.tbl
  orders.tbl
  lineitem.tbl
```

To generate TPC-H 3G raw data, download the official TPC-H Tools package.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Docker is required for execution evaluation.

## Evaluation

Start the PostgreSQL benchmark databases and eval container:

```bash
bash scripts/db_up.sh
```

Run patch-style evaluation on the bundled benchmark copy:

```bash
EVAL_SQL_MODE=patch \
EVAL_RESPONSE_FIELD=prediction \
EVAL_INPUT_FILE=eff-sql-pg.jsonl \
bash scripts/run_eval.sh
```

For direct full-SQL outputs:

```bash
EVAL_SQL_MODE=end2end \
EVAL_RESPONSE_FIELD=prediction \
EVAL_INPUT_FILE=eff-sql-pg.jsonl \
bash scripts/run_eval.sh
```

Aggregate metrics:

```bash
bash scripts/aggregate_eval.sh
```

Stop the databases:

```bash
bash scripts/db_down.sh
```

By default, evaluation uses PostgreSQL scale BIRD-Interact databases and TPC-H 3G. Outputs are written to `outputs/postgres/`.

To evaluate the Hugging Face benchmark file, start the containers again if you stopped them.

```bash
EVAL_SQL_MODE=patch \
EVAL_RESPONSE_FIELD=prediction \
EVAL_INPUT_FILE=effi-sql-pg.jsonl \
bash scripts/run_eval.sh
```

TPC-H PostgreSQL is initialized through:

```text
docker/tpch/postgresql/init/01-bootstrap.sh
docker/tpch/postgresql/import.sh
```

To import only the TPC-H database after placing raw data:

```bash
SMALLDB_ONLY=0 BUILD_IMAGES=0 docker compose -f docker/compose/tpch.yml up -d tpch_postgresql_3g
```

To rebuild an initialized TPC-H database after replacing the raw data, use the commands below. **Back up any data you need first.** The `down -v` command removes the Compose volumes and their stored data.

```bash
docker compose -f docker/compose/tpch.yml down -v
docker compose -f docker/compose/tpch.yml up -d tpch_postgresql_3g
```

## Training

PAR-T uses verl. See the [training guide](par_sql/training/) for additional GRPO settings.

Run Patch Generator SFT:

```bash
bash scripts/run_train_sft.sh
```

Run Constraint Aligner SFT warmup:

```bash
TRAIN_DATA=data/training/correctness-aligner/train.parquet \
DEV_DATA=data/training/correctness-aligner/dev.parquet \
MODEL_PATH=/path/to/base-model \
OUTPUT_DIR=checkpoints/correctness-aligner-sft \
bash scripts/run_train_sft.sh
```

The `correctness-aligner-training-dataset` files are Constraint Aligner SFT warmup data.
