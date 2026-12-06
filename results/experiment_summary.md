# DiCo-NLI English Track --- Experiment Summary

## 1. Task Overview

This project investigates the English track of **SemEval-2027 Task 2:
DiCo-NLI**. The task is a fine-grained Natural Language Inference (NLI)
problem with four labels:

-   `EQUIVALENCE`
-   `FORWARD_ENTAILMENT`
-   `BACKWARD_ENTAILMENT`
-   `NEGATIVE_OTHER`

For reversed sentence pairs, the label mapping is:

  Original label          Reversed-pair label
  ----------------------- -----------------------
  `EQUIVALENCE`           `EQUIVALENCE`
  `FORWARD_ENTAILMENT`    `BACKWARD_ENTAILMENT`
  `BACKWARD_ENTAILMENT`   `FORWARD_ENTAILMENT`
  `NEGATIVE_OTHER`        `NEGATIVE_OTHER`

## 2. Dataset Summary

The training and development splits were organized by `pair_id` to avoid
pair overlap between splits.

  Split      Rows   Unique pair IDs
  ------- ------- -----------------
  Train     3,042             1,760
  Dev         660               383

Training-set structure: - 1,282 complete reversible pairs. - 478
singleton examples; all 478 have the `NEGATIVE_OTHER` label.

Development-set structure: - 277 complete reversible pairs (554 rows). -
106 singleton examples.

Label distribution:

  Label                     Train   Dev
  ----------------------- ------- -----
  `EQUIVALENCE`               802   174
  `FORWARD_ENTAILMENT`        881   190
  `BACKWARD_ENTAILMENT`       881   190
  `NEGATIVE_OTHER`            478   106

The unlabeled trial set contains 797 rows: 336 complete pairs and 125
singleton examples. It was used to validate the prediction pipeline and
output format, not to calculate model performance.

## 3. Evaluation Metrics

The official evaluation uses:

-   **Weighted F1**: class-support-weighted F1 score.
-   **SoftCons**: reversal consistency.
-   **HardCons**: pair-level correctness, requiring both members of a
    pair to be predicted correctly.

Performance values below are development-set results unless stated
otherwise.

## 4. Experiments

### 4.1 TF-IDF Baselines

  --------------------------------------------------------------------------
  Experiment               Weighted F1           SoftCons           HardCons
  ----------------- ------------------ ------------------ ------------------
  Combined-text                 0.4389                ---                ---
  TF-IDF + Logistic                                       
  Regression                                              

  Separate TF-IDF               0.4705             0.8700             0.5235
  representations                                         
  for text1/text2 +                                       
  Logistic                                                
  Regression                                              

  Separate TF-IDF +             0.4801             0.7690             0.4729
  class-weighted                                          
  Logistic                                                
  Regression                                              
  --------------------------------------------------------------------------

The separate-text representation improved Weighted F1 over the
combined-text baseline. Applying class weights increased Weighted F1
slightly, while the consistency and hard-consistency scores decreased.

### 4.2 DistilBERT Baseline

Model: `distilbert-base-uncased`

Training setup: - Google Colab Tesla T4 GPU. - 3 epochs. - Batch size:
16. - Learning rate: `2e-5`. - Weight decay: `0.01`. - Maximum sequence
length: 128. - Cross-entropy loss. - Gradient clipping with maximum norm
1.0.

Training loss by epoch:

  Epoch     Training loss
  ------- ---------------
  1                1.2710
  2                0.9772
  3                0.6742

Development results:

  Metric           Score
  ------------- --------
  Accuracy        0.6167
  Weighted F1     0.6056
  SoftCons        0.7220
  HardCons        0.6101

Class-level F1:

  Label                         F1
  ----------------------- --------
  `EQUIVALENCE`             0.5865
  `FORWARD_ENTAILMENT`      0.6667
  `BACKWARD_ENTAILMENT`     0.7095
  `NEGATIVE_OTHER`          0.3412

The `NEGATIVE_OTHER` class had a recall of 0.2736 in this baseline.

### 4.3 Class-Weighted DistilBERT

Class weights used:

  Label                     Weight
  ----------------------- --------
  `EQUIVALENCE`             0.9483
  `FORWARD_ENTAILMENT`      0.8632
  `BACKWARD_ENTAILMENT`     0.8632
  `NEGATIVE_OTHER`          1.5910

Development results:

  Metric                       Score
  ------------------------- --------
  Weighted F1                 0.5774
  SoftCons                    0.6065
  HardCons                    0.4946
  `NEGATIVE_OTHER` recall     0.4151

Class weighting increased `NEGATIVE_OTHER` recall compared with the
baseline, but reduced the overall metrics.

### 4.4 Reversal Augmentation

The 478 singleton training examples (all labeled `NEGATIVE_OTHER`) were
reversed while retaining their label. The training set therefore
increased from 3,042 to 3,520 rows.

The best reported result (epoch 3) was:

  Metric                          Score
  ---------------------------- --------
  Weighted F1                    0.6053
  SoftCons                       0.5523
  HardCons                       0.4910
  `NEGATIVE_OTHER` recall        0.5660
  `NEGATIVE_OTHER` precision     0.3550

This experiment improved `NEGATIVE_OTHER` recall, but did not improve
the overall results compared with the original DistilBERT baseline.

### 4.5 Pair-Aware Inference

A pair-aware decoding method was applied at inference time to complete
reversible pairs. For each candidate label on one member, the method
scores the corresponding reversal-compatible label on the other member
using the two prediction-logit vectors. The best-scoring compatible
label combination is selected.

This is an inference-time decoding step; it does not use development
gold labels and does not retrain the model.

Reported development results for the original DistilBERT model with
pair-aware inference:

  Metric           Score
  ------------- --------
  Weighted F1     0.6283
  SoftCons        0.9386
  HardCons        0.7112
  Accuracy        0.6409

The pair-aware results improved the reported Weighted F1, SoftCons, and
HardCons compared with the original DistilBERT baseline.

**Validation note:** The pair-aware decoding procedure is designed to
produce reversal-compatible predictions for every complete pair.
However, the reported official SoftCons value (0.9386) does not equal
1.0. A direct pair-by-pair consistency diagnostic is therefore still
required before claiming perfect consistency or finalizing this result
for publication.

## 5. Trial-Set Pipeline Validation

The unlabeled trial set contains 797 instances: - 336 complete pairs. -
125 singleton instances.

Pair-aware inference generated 797 predictions. The output was checked
for: - Expected columns: `instance_id`, `label`. - 797 rows. - 797
unique instance IDs. - No missing predictions. - 336 complete prediction
pairs.

The prediction distribution was:

  Label                     Count
  ----------------------- -------
  `FORWARD_ENTAILMENT`        291
  `BACKWARD_ENTAILMENT`       270
  `EQUIVALENCE`               154
  `NEGATIVE_OTHER`             82

Because the trial set is unlabeled, these counts are not performance
metrics. They only document the generated predictions and
pipeline/output validation.

## 6. Reproducibility and Artifacts

The experiments used random seed `42`, as recorded by the project team.
Exact reproducibility across hardware/software environments has not been
independently established.

Relevant artifacts include: - Main implementation notebook. -
Development prediction files. - Trial prediction file. - Experiment
summary. - Saved model checkpoints (kept outside the repository if they
exceed GitHub's file-size limits).

Do not commit API keys, passwords, or other credentials. Before
publishing dataset files, verify that the task dataset's license and
competition rules permit redistribution.

## 7. Main Findings

1.  Separate TF-IDF representations for the two texts outperformed the
    combined-text TF-IDF baseline.
2.  The original DistilBERT baseline achieved a Weighted F1 of 0.6056 on
    the development set.
3.  Class weighting and reversal augmentation increased `NEGATIVE_OTHER`
    recall but reduced overall performance metrics.
4.  Pair-aware inference improved the reported development metrics over
    the original DistilBERT baseline.
5.  The SoftCons discrepancy must be diagnosed before making a claim of
    perfect reversal consistency.
6.  Trial-set results validate the inference and output pipeline only;
    they do not establish predictive performance because the trial set
    is unlabeled.
