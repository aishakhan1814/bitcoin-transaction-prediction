# Methodology and limitations

## Subtask I

The pilot predicts links to existing Bitcoin addresses using a native PyTorch GCN implementation. The run used the Blackmail category, one run, two epochs, batch size 32, and learning rate 0.001. It produced 216 test predictions.

This is not the paper's full protocol: the paper reports 50 epochs and five runs, and the implementation environment differs from the original DGL-based setup.

## Subtask II

The pilot predicts whether Bitcoin flow associated with an illicit address reaches a new address. It uses the authors' released path-feature files and a Random Forest classifier for Blackmail. The run used 10,000 rows from a 58,556-row file, one run, seed 42, and a grouped split.

The source file's class counts are reversed relative to the counts reported in the paper's Table 6. The positive-label semantics have not been independently verified. Therefore, comparisons of class-specific metrics should be treated cautiously.

## Interpretation

The results establish that the pilot pipelines execute and produce measurable outputs. They do not establish exact reproduction of the paper or validate generalization across all categories and models.
