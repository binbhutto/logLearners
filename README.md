# LogLearners: Identifying Compromised AI Functions in Serverless Systems

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18717605.svg)](https://doi.org/10.5281/zenodo.18717605)

This repository contains the artifact for the paper *"LogLearners: Identifying Compromised AI Functions in Serverless Systems"* accepted at IEEE/ACM CCGrid 2026. It includes the system call dataset, all detection method implementations, the serverless functions used in the testbed, and the data collection pipeline.

## Contents

- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Reproducing Paper Results](#reproducing-paper-results)
- [Dataset](#dataset)
- [Functions](#functions)
- [Testbed Setup](#testbed-setup)
- [License](#license)
- [Citation](#citation)

## Repository Structure

```
logLearners/
├── dataset/                    # System call dataset (~270K idle + ~1.6M under load)
│   ├── data_archived.zip       #   Compressed archive (~66 MB -> ~2 GB)
│   ├── data/                   #   Raw NDJSON logs and parsed CSVs
│   └── data_staged/            #   Consolidated per-function CSVs (30 files each)
├── detection_methods/          # ML-based detection models (Paper Section IV-D, Table II)
│   ├── 01_svm/                 #   SVM with RBF kernel
│   ├── 02_xgboost/             #   XGBoost
│   ├── 03_1d-cnn/              #   1D Convolutional Neural Network
│   ├── 04_transformer/         #   Transformer encoder
│   └── 05_gnn/                 #   Graph Neural Network (GCN)
├── data_analysis/              # Exploratory data analysis and visualizations
│   ├── eda.ipynb               #   Syscall visualizations (Paper Figures 3, 4)
│   ├── syscall_dist_per_run.ipynb  # Distribution analysis (Paper Figure 2)
│   └── data_formatter.ipynb    #   Raw-to-staged data processing
├── functions/                  # OpenFaaS function definitions and deployment configs
│   ├── utility_functions/      #   20 benign functions (10 AI + 10 non-AI)
│   └── compromised_functions/  #   10 compromised function variants
├── src/                        # Source handlers for serverless functions
│   ├── utility_functions/      #   Benign function implementations
│   └── compromised_functions/  #   Compromised function implementations (4 attack types)
├── syscall_recorder/           # Data collection pipeline scripts
│   ├── system_bootstrap.bash   #   Environment setup (Docker, Minikube, OpenFaaS, traceloop)
│   ├── record.sh               #   Idle-state recording
│   └── record_with_func_invc.sh#   Recording under workload
├── configs/                    # Experiment configuration
│   ├── data_splits.yaml        #   Train/test split definitions
│   └── config_loader.py        #   Split loader utility
├── LICENSE                     # MIT (code) + CC-BY-4.0 (data)
├── CITATION.cff                # Machine-readable citation
└── requirements.txt            # Python dependencies for analysis/detection
```

## Requirements

### Hardware

Experiments were conducted on a system with:
- AMD Opteron 6272 processor (32 CPUs)
- 56 GB RAM
- CUDA-enabled GPU (for deep learning models)

The detection notebooks can run on any machine with at least 16 GB RAM. A CUDA GPU speeds up the CNN, Transformer, and GNN training but is not strictly required.

### Software

- Python 3.10+
- Jupyter Notebook or JupyterLab
- CUDA toolkit (optional, for GPU acceleration)

For testbed reproduction only (not needed to run detection notebooks):
- Ubuntu 24.04 LTS
- Docker
- Minikube with Docker driver
- OpenFaaS CE
- kubectl-gadget (Inspektor Gadget) with [modified traceloop](https://github.com/binbhutto/traceloop-modified)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/binbhutto/logLearners.git
cd logLearners
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Extract the dataset

```bash
cd dataset
unzip data_archived.zip
cd ..
```

This produces `dataset/data/` (raw logs) and `dataset/data_staged/` (processed CSVs). The detection notebooks use the processed CSVs in `dataset/data_staged/func_invc_present/processed_data/`.

### 4. Verify the setup

Open and run any detection notebook to confirm everything works:

```bash
jupyter notebook detection_methods/01_svm/svm.ipynb
```

## Reproducing Paper Results

The table below maps each paper artifact (figure or table) to the notebook or directory that produces it.

| Paper Artifact | Description | Notebook / Directory |
|---|---|---|
| Table III | Function descriptions and types | [src/utility_functions/README.md](src/utility_functions/README.md), [src/compromised_functions/README.md](src/compromised_functions/README.md) |
| Figure 4 | Syscall distribution per run (violin plot) | [data_analysis/syscall_dist_per_run.ipynb](data_analysis/syscall_dist_per_run.ipynb) |
| Figures 5(a), 5(b) | Syscall sequences (idle and under workload) | [data_analysis/eda.ipynb](data_analysis/eda.ipynb) |
| Table V (SVM rows) | SVM detection results | [detection_methods/01_svm/svm.ipynb](detection_methods/01_svm/svm.ipynb), [detection_methods/01_svm/svm_all_feat.ipynb](detection_methods/01_svm/svm_all_feat.ipynb) |
| Table V (XGBoost rows) | XGBoost detection results | [detection_methods/02_xgboost/xgboost.ipynb](detection_methods/02_xgboost/xgboost.ipynb), [detection_methods/02_xgboost/xgboost_all_feat.ipynb](detection_methods/02_xgboost/xgboost_all_feat.ipynb) |
| Table V (1D-CNN rows) | 1D-CNN detection results | [detection_methods/03_1d-cnn/1d_cnn.ipynb](detection_methods/03_1d-cnn/1d_cnn.ipynb), [detection_methods/03_1d-cnn/1d_cnn_all_feat.ipynb](detection_methods/03_1d-cnn/1d_cnn_all_feat.ipynb) |
| Table V (Transformer rows) | Transformer detection results | [detection_methods/04_transformer/transformer.ipynb](detection_methods/04_transformer/transformer.ipynb), [detection_methods/04_transformer/transformer_all_feat.ipynb](detection_methods/04_transformer/transformer_all_feat.ipynb) |
| Table V (GNN rows) | GNN detection results (combined features) | [detection_methods/05_gnn/gnn_all_feat.ipynb](detection_methods/05_gnn/gnn_all_feat.ipynb) |

Each detection method directory contains two notebooks:
- `<method>.ipynb` -- experiments with individual feature types (syscall identities, return values, parameters)
- `<method>_all_feat.ipynb` -- experiments with combined features

Window sizes evaluated: 250, 500, 1000, 2000 system calls.

## Dataset

The dataset contains system call traces recorded from 30 serverless functions deployed on OpenFaaS/Kubernetes:

| Category | IDs | Count | Description |
|---|---|---|---|
| AI Functions (AF) | 001--010 | 10 | Functions running ML/AI workloads |
| Non-AI Functions (NF) | 011--020 | 10 | Functions running conventional workloads |
| Compromised Functions (CF) | 021--030 | 10 | AI functions injected with malicious payloads |

Recording conditions:
- **Idle**: ~270K syscalls total (health-check activity only)
- **Under workload**: ~1.6M syscalls total (HTTP requests every 2 seconds)

Each CSV file has columns: `run`, `syscall`, `Ret` (return value), `parameters`.

See [dataset/README.md](dataset/README.md) for full details on the data format and directory layout.

## Functions

### Benign Functions (20)

Ten AI/ML functions (text summarizer, anomaly detector, sentiment analyzer, k-means clustering, decision tree classifier, linear regression, naive Bayes classifier, PCA, topic modeling, time series forecaster) and ten non-AI utility functions (CSV processor, data encrypter, data validator, email parser, hash generator, image processor, JSON/XML converter, PDF generator, QR code generator, URL shortener).

### Compromised Functions (10)

Created by injecting four attack types into three base AI functions (decision tree, k-means, time series forecaster):

| Attack Type | Description |
|---|---|
| Information Stealing | Reads sensitive files, collects host info, exfiltrates data |
| Code Execution | Downloads and executes arbitrary Python code |
| Command Execution | Runs shell commands, sends results to attacker |
| File Operation | Downloads, executes, and removes malicious binaries |

See [src/compromised_functions/README.md](src/compromised_functions/README.md) for detailed attack patterns.

## Testbed Setup

The testbed runs OpenFaaS on Kubernetes (Minikube with Docker driver) on a single node. System calls are captured using [traceloop](https://inspektor-gadget.io/docs/latest/gadgets/traceloop) from Inspektor Gadget, an eBPF-based kernel-space monitoring tool. An automated pipeline (see `syscall_recorder/`) deploys functions, generates workload via HTTP POST requests at 2-second intervals, and records 100 execution traces per function with 3-second capture windows.

To set up the testbed from scratch, see [syscall_recorder/README.md](syscall_recorder/README.md).

## License

- **Code**: [MIT License](LICENSE)
- **Dataset** (`dataset/` directory): [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)

## Citation

If you use this artifact, please cite:

```bibtex
@inproceedings{bhutto2026loglearners,
  title     = {LogLearners: Identifying Compromised AI Functions in Serverless Systems},
  author    = {Bhutto, Adil Bin and Elmroth, Erik and Bhuyan, Monowar},
  booktitle = {IEEE/ACM International Symposium on Cluster, Cloud and Internet Computing (CCGrid)},
  year      = {2026},
  publisher = {IEEE}
}
```
