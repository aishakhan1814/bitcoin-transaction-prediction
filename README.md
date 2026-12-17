# Bitcoin Transaction Prediction — Pilot Implementations

This repository documents pilot implementations of the two subtasks described in:

**Zhou et al., “Next one: Predicting the future transaction of illicit addresses in the Bitcoin transaction network by a graph neural network,” _Blockchain: Research and Applications_, DOI: [10.1016/j.bcra.2025.100415](https://doi.org/10.1016/j.bcra.2025.100415).**

> **Scope:** These are pilot implementations and preliminary comparisons, not exact reproductions of the paper's complete experiments. The limitations and deviations are documented below and in the result folders.

## Repository structure

- `subtask_1_existing_address/`: native PyTorch GCN pilot notebook and saved results.
- `subtask_2_new_address/`: corrected pilot notebook and saved Blackmail/RF results.
- `docs/`: methodology and limitations.

## Subtask I — Existing-address prediction

A native PyTorch implementation of a Graph Convolutional Network (GCN) was run for the Blackmail category.

Pilot configuration:
- One run, two epochs
- Batch size 32; learning rate 0.001
- 216 test predictions
- Native PyTorch implementation rather than the original DGL environment

Pilot metrics:
| Metric | Pilot |
|---|---:|
| Accuracy | 64.35% |
| Precision | 63.25% |
| Recall | 68.52% |
| F1-score | 65.78% |

Confusion matrix: TP=74, FP=43, TN=65, FN=34.

Paper Table 7 reports for Blackmail/GCN: Accuracy 77.3%, Precision 95.4%, Recall 70.1%, F1-score 80.8%. The pilot differs substantially, particularly in accuracy and precision. The paper describes five runs and 50 epochs; this pilot used one run and two epochs. Do not interpret it as an exact reproduction.

## Subtask II — New-address prediction

The pilot uses the authors' released path-feature dataset and evaluates Random Forest for the Blackmail category.

Pilot configuration:
- 10,000 rows loaded from a dataset containing 58,556 rows
- One run; random seed 42
- Grouped train/test split
- 1,325 test samples

Pilot metrics:
| Metric | Pilot |
|---|---:|
| Accuracy | 67.40% |
| Precision | 62.63% |
| Recall | 76.84% |
| F1-score | 69.01% |

Confusion matrix: TN=412, FP=287, FN=145, TP=481.

Paper Table 8 reports for Blackmail/Random Forest: Accuracy 66.9%, F1-score 66.8%, Precision 65.9%, Recall 67.6%. These are preliminary comparisons only; the pilot uses a subset and one run, while the paper reports five runs.

### Important data caveat

The loaded Blackmail file contains 28,714 positive and 29,842 negative labels, whereas the paper's Table 6 reports 29,842 positive and 28,714 negative labels. The class counts are reversed. The semantic meaning of the encoded positive label has not been independently verified. This discrepancy must be resolved before treating the metrics as directly comparable.

The experiment uses a grouped split, and the released feature files do not contain the labelled transaction hash needed to independently verify transaction-level grouping.

## Data and reproducibility

The preprocessed Subtask II `.npz` datasets and model checkpoints are not included in this repository. This avoids committing large data/model files and avoids redistributing source data unnecessarily. The notebook expects the relevant preprocessed files to be supplied in its configured data directory. See `subtask_2_new_address/data/README.md`.

The Subtask I notebook retrieves the authors' released graph files from the repository commit recorded in its configuration. Check the notebook's data setup cell before running.

Both notebooks were developed for Google Colab. Runtime/library versions and run configurations are recorded in the result artifacts where available.

## Limitations

1. Only one category/model combination was piloted for each subtask.
2. Neither pilot follows the paper's full five-run protocol.
3. Subtask I used two epochs rather than the paper's 50 epochs.
4. Subtask II used a 10,000-row subset and has an unresolved label-count/label-direction caveat.
5. Implementation choices and environment differences may affect results.

## Running

Open the relevant `.ipynb` notebook in Google Colab. Follow its setup and data instructions from the first cell onward. Do not switch to full-experiment settings unless the complete data and compute requirements have been checked.
