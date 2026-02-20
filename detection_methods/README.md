# Detection Methods

Five detection methods evaluated across four feature types (syscall identities, return values, parameters, combined) and four context window sizes (250, 500, 1000, 2000 system calls). Results correspond to Table II in the paper.

## Methods and Hyperparameters

| Method | Key Hyperparameters |
|---|---|
| **SVM (RBF)** | C=1.0, gamma=scale, z-score normalization |
| **XGBoost** | 100 estimators, max depth 6, learning rate 0.1, subsample 0.8 |
| **1D-CNN** | Embedding dim 64, kernels {3,5,7}, 64 filters, dropout 0.3, Adam lr=0.001, 20 epochs |
| **Transformer** | 2 encoder layers, 4 attention heads, embed dim 64, FFN dim 128, dropout 0.1, 6 epochs |
| **GNN (GCN)** | 3 GCN layers, hidden dim 128, dropout 0.3, residual connections, mean+max pooling, 20 epochs |

## Notebook Map

Each method directory contains one or two notebooks:

| Directory | Notebook | Feature Types | Paper Reference |
|---|---|---|---|
| `01_svm/` | `svm.ipynb` | Syscalls, Return values, Parameters | Table V -- SVM rows |
| `01_svm/` | `svm_all_feat.ipynb` | Combined (all features) | Table V -- SVM, Combined row |
| `02_xgboost/` | `xgboost.ipynb` | Syscalls, Return values, Parameters | Table V -- XGBoost rows |
| `02_xgboost/` | `xgboost_all_feat.ipynb` | Combined | Table V -- XGBoost, Combined row |
| `03_1d-cnn/` | `1d_cnn.ipynb` | Syscalls, Return values, Parameters | Table V -- 1D-CNN rows |
| `03_1d-cnn/` | `1d_cnn_all_feat.ipynb` | Combined | Table V -- 1D-CNN, Combined row |
| `04_transformer/` | `transformer.ipynb` | Syscalls, Return values, Parameters | Table V -- Transformer rows |
| `04_transformer/` | `transformer_all_feat.ipynb` | Combined | Table V -- Transformer, Combined row |
| `05_gnn/` | `gnn_all_feat.ipynb` | Combined | Table V -- GNN row |

## How to Run

From the repository root, with dependencies installed and dataset extracted:

```bash
jupyter notebook detection_methods/01_svm/svm.ipynb
```

Run all cells in order. Each notebook loads data from `dataset/data_staged/func_invc_present/processed_data/`, trains models for each window size, and prints detection rate (DR), false positive rate (FPR), and F1-score.

## Feature Types

- **Syscall identities**: Frequency vectors over 80 unique syscall names
- **Return values**: Frequency vectors over unique return value tokens
- **Parameters**: Sentence embeddings (384-dim) via all-MiniLM-L6-v2
- **Combined**: Concatenation of all three feature types
