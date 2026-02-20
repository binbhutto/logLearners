# Dataset

## Extracting the Archive

```bash
unzip data_archived.zip
```

This extracts into two directories: `data/` and `data_staged/`. The archive is ~66 MB compressed and ~2 GB uncompressed.


## Directory Structure

```
dataset/
├── data_archived.zip
├── data/
│   ├── func_invc_present/        # Logs captured during active function invocations
│   │   ├── 20251123_012402/
│   │   ├── 20251205_064848/
│   │   └── 20251207_054410/
│   └── func_invc_absent/         # Logs captured with no function invocations
│       ├── 20251122_234455/
│       ├── 20251205_035117/
│       └── 20251206_232353/
└── data_staged/
    ├── func_invc_present/
    │   └── processed_data/       # 30 consolidated CSVs
    └── func_invc_absent/
        └── processed_data/       # 30 consolidated CSVs
```

## `data/` — Raw Collected Data

Each timestamp-named subdirectory represents a single data collection run. Inside, every monitored function pod has a pair of files:

- **`.json`** — Raw NDJSON container event logs (lifecycle events, syscall traces, container metadata).
- **`_syscalls.csv`** — Parsed syscall traces extracted from the JSON logs.

File naming pattern: `<run_number>_logs_<function-name>-<pod-hash>.[json|_syscalls.csv]`

### CSV columns

| Column | Description |
|---|---|
| `run` | Invocation run number within the collection session |
| `syscall` | Linux syscall name (e.g. `futex`, `read`, `write`) |
| `Ret` | Syscall return value |
| `parameters` | Syscall arguments as a comma-separated string |

## `data_staged/` — Processed Data

Contains consolidated CSV files (same schema as above) ready for analysis. Runs from all collection sessions are merged per function pod into a single file.

Each subdirectory holds 30 files — 10 per function category:

| Prefix | Category | IDs | Description |
|---|---|---|---|
| `AF` | AI Function | 001–010 | Functions running AI/ML workloads |
| `NF` | Non-AI Function | 011–020 | Functions running conventional (non-AI) workloads |
| `CF` | Contaminated Function | 021–030 | AI functions injected with a specific compromised type |

File naming pattern: `<NNN>_<CATEGORY>_logs_<function-name>-<pod-hash>_syscalls.csv`
