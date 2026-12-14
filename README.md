# NoSQL Database (Redis) Memory Forensics

Identifying executed Redis commands from process memory snapshots using
byte-frequency features and machine learning. This repository provides the full
research pipeline: controlled data collection, ELF-based memory region
identification and validation, feature extraction, model training and evaluation
with leave-one-session-out cross-validation and nested hyperparameter search, and
statistical significance testing.

---

## Table of contents

- [Overview](#overview)
- [Motivation](#motivation)
- [Repository layout](#repository-layout)
- [Installation](#installation)
- [Dataset](#dataset)
- [Pipeline](#pipeline)
  - [1. Snapshot collection](#1-snapshot-collection)
  - [2. Feature extraction](#2-feature-extraction)
  - [3. Model training and evaluation](#3-model-training-and-evaluation)
  - [4. Region validation](#4-region-validation)
  - [5. Significance testing](#5-significance-testing)
- [Memory region identification](#memory-region-identification)
- [Evaluation metrics](#evaluation-metrics)
- [Validation protocol](#validation-protocol)
- [Reproducing the results](#reproducing-the-results)
- [Notes and limitations](#notes-and-limitations)
- [Citation](#citation)

---

## Overview

Redis is an in-memory NoSQL database. When a Redis process is captured as a
memory image (core dump), that image is often the only available evidence of
database activity, for example when logs are missing, incomplete, or untrusted.
This project investigates whether the command executed on a Redis instance can be
identified from the byte content of its process memory, using machine learning.

The approach is:

1. Execute a known Redis command and capture the process memory immediately
   afterwards, so each snapshot is labelled with exactly one command.
2. Parse each snapshot as an ELF core dump and assign its segments to memory
   regions (static / data / heap).
3. Represent each region as a normalised 256-bin byte-frequency histogram.
4. Train classifiers to predict the command from these features, evaluated with
   session-aware cross-validation to avoid leakage.

The study covers **18 commands** across the String, Hash, List, and Set data
structures, captured over **48 sessions** (`N = 6858` snapshots in the balanced
evaluation set).

## Motivation

Database forensics has largely addressed relational systems and their on-disk
artifacts. In-memory NoSQL databases such as Redis keep both the data and the
recent activity primarily in volatile memory, which shifts the forensic problem
from disk to memory. An investigator with a memory image but without trustworthy
logs needs a way to recover what operations were executed. This repository
studies that question for Redis and provides a reproducible pipeline.

## Repository layout

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── configs/
│   ├── schemas.md          # School and E-Commerce schemas used for data generation
│   └── operations.md       # the 18 commands by data structure and operation type
└── src/
    ├── collect_snapshots.py  # execute commands + capture memory snapshots (gcore)
    ├── extract_features.py   # ELF region assignment + byte-frequency histograms
    ├── train_evaluate.py     # LOGO cross-validation + nested hyperparameter search
    ├── validate_regions.py   # validate region identity (/proc/maps, GDB, marker)
    └── mcnemar_test.py       # McNemar's test between regions or models
```

## Installation

```bash
git clone https://github.com/moiz820/NoSql-database-Redis-Forensics.git
cd NoSql-database-Redis-Forensics
pip install -r requirements.txt
```

`requirements.txt`:

```
redis, numpy, pandas, scikit-learn, scipy, xgboost, pyelftools, statsmodels
```

Snapshot collection (`collect_snapshots.py`) and region validation
(`validate_regions.py`) additionally require a **Linux** host with:

- **Redis 7.0.x** running locally,
- **gcore** (part of gdb),
- **root privileges** (gcore and GDB attach to the Redis process).

Feature extraction, training, evaluation, and significance testing run on any
platform with Python 3.9+.

## Dataset

The study dataset is stored under a working directory; the default in the scripts
is `C:\Users\moizz\Downloads\new shared\dataset` and can be changed with
`--out-dir` / `--dataset-dir` / `--features`.

Each executed command produces one `.core` snapshot, organised by operation type
and command:

```
dataset/
├── dataset.csv                      # index: one row per snapshot
├── Write/
│   ├── SET/    sess0_snapshot_set_0.<pid> ...
│   ├── APPEND/ ...
│   └── ...
├── Read/
│   ├── GET/    ...
│   └── ...
└── Delete/
    ├── GETDEL/ ...
    └── ...
```

`dataset.csv` columns:

| column | meaning |
|--------|---------|
| timestamp | capture time |
| session | capture session id (used as the CV group) |
| data_structure | String / Hash / List / Set |
| operation | Write / Read / Delete |
| command | the Redis command (label) |
| index | capture index within the session |
| core_path | path to the `.core` snapshot |
| resp_markers | RESP marker count (validity check) |

The raw `.core` snapshots are large and are **not** committed to the repository
(see `.gitignore`); they are available on request. `region_feats.npz` (the
extracted features) is likewise not committed.

## Pipeline

### 1. Snapshot collection

Executes the write → read → delete capture loop. For each command the script
runs the command, logs it, and captures the process memory with `gcore`, then
flushes the database between sessions to maintain a controlled state.

```bash
sudo python3 src/collect_snapshots.py \
    --out-dir "C:\Users\moizz\Downloads\new shared\dataset" \
    --sessions 48 \
    --end-index 8
```

Key options:

| option | default | meaning |
|--------|---------|---------|
| `--out-dir` | dataset path | output directory |
| `--sessions` | 48 | number of capture sessions |
| `--end-index` | 8 | captures per command per session |
| `--port` | 6379 | Redis port |
| `--expect-version` | 7.0 | required Redis major.minor |
| `--min-markers` | 20 | minimum RESP markers for a valid snapshot |

Output: the `.core` snapshots and `dataset.csv`.

Collection algorithm (summary):

```
initialise Redis connection, counters, log
while any of write/read/delete index < END_INDEX:
    for each entity in the schema:
        for each record:
            build a unique key
            if write_index  < END: run Write  command, log, gcore, write_index++
            if read_index   < END: run Read   command, log, gcore, read_index++
            if delete_index < END: run Delete command, log, gcore, delete_index++
    flush database  (fresh state)
    move to next data instance
```

### 2. Feature extraction

Parses each `.core` file, assigns segments to regions, and builds a normalised
256-bin byte-frequency histogram per region.

```bash
python3 src/extract_features.py \
    --dataset-dir "C:\Users\moizz\Downloads\new shared\dataset" \
    --out-name region_feats.npz
```

Output: `region_feats.npz` containing `X_all`, `X_heapdata`, `X_static`,
`X_heap`, `X_data` (each `[n_snapshots, 256]`), `y` (command labels), and `g`
(session group ids).

### 3. Model training and evaluation

Runs the five models with 48-fold leave-one-session-out cross-validation and
nested hyperparameter search, then writes per-class metrics and the confusion
matrix.

```bash
python3 src/train_evaluate.py \
    --features "C:\Users\moizz\Downloads\new shared\dataset\region_feats.npz" \
    --region all \
    --out-dir "C:\Users\moizz\Downloads\new shared\results"
```

Key options:

| option | default | meaning |
|--------|---------|---------|
| `--region` | all | region to classify on: all / heapdata / static / heap / data |
| `--models` | all five | subset of models to run |
| `--n-iter` | 30 | randomized-search iterations per outer fold |

Models: Decision Tree (DT), Random Forest (RF), XGBoost, Support Vector Machine
(SVM), k-Nearest Neighbors (KNN). SVM uses an RBF kernel with standardisation and
PCA(50); KNN uses standardised features.

Outputs per model: `metrics_<model>.csv` (per-class P/R/F1 and macro-averages,
computed from the same pooled predictions as the confusion matrix) and
`confusion_<model>.csv`.

### 4. Region validation

Validates the region identification against ground truth on a live Redis
instance, using three independent methods.

```bash
sudo python3 src/validate_regions.py --out-dir /path/to/region_validation
```

For each large anonymous segment it reports the guard-page rule verdict alongside
the kernel mapping label (`/proc/PID/maps`), whether a GDB thread stack pointer
falls inside it, and whether the uniquely seeded keyspace marker is present.

### 5. Significance testing

Compares two classifiers (two regions, or two models) with McNemar's test, using
pooled per-sample predictions.

```bash
python3 src/mcnemar_test.py preds_XGBoost_data.npz preds_XGBoost_heap.npz
```

All pairs among the supplied prediction files are compared. Each file must
contain `y_true` and `pred` arrays in the same sample order.

## Memory region identification

Each snapshot is an ELF core dump whose loadable segments are assigned to three
regions using two properties: NT_FILE membership (file-backed vs anonymous) and
segment size (`p_filesz`, the bytes stored in the file).

| Region | Rule | Typical contents |
|--------|------|------------------|
| **static** | listed in the NT_FILE note | Redis binary and shared libraries |
| **data**   | anonymous, `p_filesz` ≥ 4 MiB | large allocator region holding the keyspace |
| **heap**   | anonymous, `p_filesz` < 4 MiB | small runtime allocations |

The 4 MiB boundary lies in the empty gap of the observed segment-size
distribution: anonymous segments are either ≤ 2.5 MiB or exactly 8 MiB, with
nothing in between. Any threshold between 3 and 6 MiB yields the same partition.

**Distinguishing the keyspace from thread stacks.** Size alone does not separate
the two large anonymous types, since each 8 MiB segment may be either the keyspace
allocator region or a thread stack. They are distinguished by the 4 KiB no-access
guard page preceding each thread stack. This identification was validated against
three independent sources (`validate_regions.py`):

1. **`/proc/PID/maps`** — kernel mapping labels, ranges, and permissions.
2. **GDB thread stack pointers** — each worker-thread stack contains a live `$sp`.
3. **A uniquely seeded marker value** — present only in the keyspace (data) region.

In the validated captures, every 8 MiB segment identified as a thread stack
contained a live thread stack pointer, and the single 8 MiB segment identified as
the keyspace region contained the seeded marker. The kernel labels all five large
segments only as anonymous and does not mark the worker-thread stacks as
`[stack]`, which is why the guard-page signature is needed.

## Evaluation metrics

For each command class *c*, with TP, FP, FN the true positives, false positives,
and false negatives:

```
Precision_c = TP_c / (TP_c + FP_c)
Recall_c    = TP_c / (TP_c + FN_c)
F1_c        = 2 * Precision_c * Recall_c / (Precision_c + Recall_c)
Accuracy    = (sum over c of TP_c) / N          # C = 18 classes, N = 6858 snapshots
```

Macro-averages assign equal weight to each class (unweighted mean over the
C = 18 commands):

```
P_macro  = (1/C) * sum_c Precision_c
R_macro  = (1/C) * sum_c Recall_c
F1_macro = (1/C) * sum_c F1_c
```

All per-class metrics and the confusion matrix are computed from the same pooled
predictions, so they are mutually consistent.

## Validation protocol

Memory snapshots captured in the same session can share memory contents due to
allocation patterns and shared database state. A conventional random split could
place correlated snapshots in both training and test sets, inflating accuracy
through leakage. To avoid this, we use **Leave-One-Group-Out (LOGO)
cross-validation** with each capture session as a group:

- 48 sessions → 48 outer folds.
- In each fold, one session is held out for testing; the other 47 are used for
  training and hyperparameter optimisation.
- Each session is the test set exactly once; predictions from all folds are
  pooled for the final metrics.

**Nested hyperparameter search.** Within each outer fold, a randomized search is
run over the 47 training sessions using a grouped inner cross-validation split
(again by session), so snapshots from one session never appear on both sides of
an inner split. The best configuration is refit on the 47 training sessions and
evaluated once on the held-out session. Search spaces per model are defined in
`train_evaluate.py`.

## Reproducing the results

1. Start Redis 7.0.x locally with persistence disabled.
2. `sudo python3 src/collect_snapshots.py` to capture snapshots.
3. `python3 src/extract_features.py` to build `region_feats.npz`.
4. `python3 src/train_evaluate.py --region all` for the full-dump results; repeat
   with `--region data`, `--region heap`, `--region static`, `--region heapdata`
   for the per-region analysis.
5. `sudo python3 src/validate_regions.py` to validate region identity.
6. `python3 src/mcnemar_test.py <preds...>` for significance tests.

Results in the paper use a fixed random seed (`SEED = 0`) throughout.

## Notes and limitations

- Snapshots are captured one command at a time on a controlled instance; busy,
  multi-command workloads are out of scope for this evaluation.
- Segment sizes (8 MiB stacks, guard pages) are configuration-dependent; the
  region identification relies on the guard-page structure and content, not on
  the specific size, so it remains valid under different stack or allocator
  settings.
- Collection was performed with persistence (RDB and AOF) disabled for
  consistent snapshot sizes.
- Reported sizes are in MiB (binary): 8 MiB = 8,388,608 bytes.

## Citation

If you use this code or dataset, please cite the associated paper. A BibTeX entry
will be added here on publication.
