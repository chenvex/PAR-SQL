# Training PAR-T

PAR-T uses supervised fine-tuning (SFT) for the Patch Generator. The Constraint Aligner starts with SFT warmup and continues with GRPO. Run the commands below from the repository root after [setting up the environment](../../SETUP.md#installation).

```text
par_sql/training/
├── sft/
│   └── run_sft.sh
└── grpo/
    └── run_grpo.sh
```

GRPO uses the standard verl entry point, `verl.trainer.main_ppo`, with the PAR reward script passed through `custom_reward_function.path`.

## Training scripts

```bash
bash scripts/run_train_sft.sh
bash scripts/run_train_grpo.sh
```

Place the SFT data at these paths:

```text
data/training/patch-generator/train.parquet          # Patch Generator SFT train split
data/training/patch-generator/dev.parquet            # Patch Generator SFT dev split
data/training/correctness-aligner/train.parquet       # Constraint Aligner SFT warmup train split
data/training/correctness-aligner/dev.parquet         # Constraint Aligner SFT warmup dev split
```

## Constraint Aligner warmup

Set the model and data paths for the warmup run.

```bash
TRAIN_DATA=data/training/correctness-aligner/train.parquet \
DEV_DATA=data/training/correctness-aligner/dev.parquet \
MODEL_PATH=/path/to/base-model \
OUTPUT_DIR=checkpoints/correctness-aligner-sft \
bash scripts/run_train_sft.sh
```

## GRPO training

Set `MODEL_PATH` to the model checkpoint and supply the GRPO training and validation splits.

```bash
TRAIN_DATA=/path/to/train.parquet \
TEST_DATA=/path/to/val.parquet \
MODEL_PATH=/path/to/base-model \
OUTPUT_DIR=checkpoints/grpo \
bash scripts/run_train_grpo.sh
```

Optional GRPO resume controls:

```bash
RESUME_FROM_PATH=/path/to/global_step_150 \
TOTAL_TRAINING_STEPS=300 \
bash scripts/run_train_grpo.sh
```
