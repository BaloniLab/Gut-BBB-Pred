# Gut-BBB-Pred

**Project page:** <https://balonilab.github.io/Gut-BBB-Pred/>

## Contents

- [Model hyperparameters](#model-hyperparameters)
  - [Binary classifier](#binary-classifier-xgboost)
  - [3-class classifier](#3-class-classifier-xgboost)
- [Environment](#environment)

## Model hyperparameters

### Binary classifier (XGBoost)

| Parameter | Value |
|---|---|
| `objective` | `binary:logistic` |
| `n_estimators` | `996` |
| `max_depth` | `12` |
| `learning_rate` | `0.04206094200810728` |
| `subsample` | `0.9036700614387834` |
| `colsample_bytree` | `0.6889214959356782` |
| `min_child_weight` | `7` |
| `reg_alpha` | `9.452376230137529e-08` |
| `reg_lambda` | `0.0004978176548283257` |
| `scale_pos_weight` | `0.5425670646358787` |
| `tree_method` | `hist` |
| `device` | `cpu` |
| `n_jobs` | `10` |

### 3-class classifier (XGBoost)

| Parameter | Value |
|---|---|
| `n_estimators` | `234` |
| `max_depth` | `12` |
| `learning_rate` | `0.01771126227495409` |
| `subsample` | `0.92743500978882` |
| `colsample_bytree` | `0.6091393053099373` |
| `min_child_weight` | `8` |
| `reg_alpha` | `5.0168034437508866e-05` |
| `reg_lambda` | `3.89423123081483e-08` |
| `gamma` | `0.574869949415312` |
| `weight_strategy` | `none` |
| `weight_scale` | `1.6447473191360455` |

> `weight_strategy` and `weight_scale` are not native XGBoost parameters. Handle them in the training code rather than passing them to the model.

## Environment

The pinned package versions are listed in [`requirements.txt`](requirements.txt). Key packages:

| Package | Version |
|---|---|
| `xgboost` | 3.2.0 |
| `scikit-learn` | 1.8.0 |
| `numpy` | 2.2.6 |
| `pandas` | 2.3.3 |
| `rdkit` | 2026.3.1 |
| `optuna` | 4.8.0 |
| `shap` | 0.51.0 |

> **Known issue:** `pip install -r requirements.txt` does not resolve as pinned. For example, `jupyterlab_server==2.28.0` requires `requests>=2.31`, but the file pins `requests==2.22.0`.
