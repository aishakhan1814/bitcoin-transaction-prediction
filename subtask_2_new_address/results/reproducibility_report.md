# Reproducibility report - Subtask II (independent re-implementation)

* Mode: **PILOT**  | seed: 42 | device: cuda | output dir: `/content/drive/MyDrive/bitcoin_next_one/outputs/pilot_group_seed42`
* Categories run: ['blackmail'] | models: ['RF'] | runs per model: 1
* Library versions: {'python': '3.13.18', 'numpy': '2.4.6', 'pandas': '2.2.3', 'sklearn': '1.6.1', 'torch': '2.14.1+cu130'}

> **PILOT results are preliminary** (subset, one model, one run) and are NOT comparable to the paper's five-run experiment.

## Data checks
* blackmail: file rows=58556 (pos 28714, neg 29842); paper Table 6 = 29842/28714; diff pos -1128, neg 1128; rows used = 10000; feature columns resolved by: npz; label_type column present: False

## Protocol and caveats
* Split mode: group; drop future features: False.
* Data: authors' released path files (commit 508606f). Positive/negative counts are swapped relative to Table 6 as transcribed.
* Grouping uses transaction feature vectors; the labelled transaction hash is not in the files.
* Authors' code swaps FP/FN, so compare our Precision with the paper's Recall and vice versa.
* In paper_random mode the best neural epoch is selected on test data, so it is optimistic.