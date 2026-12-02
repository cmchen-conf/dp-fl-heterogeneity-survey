# Differentially Private Federated Learning under Client Heterogeneity

Research materials for *Differentially Private Federated Learning under Client Heterogeneity: A Critical Survey of Participation, Clipping and Privacy Accounting*.

When a federated training policy changes which clients participate, it can also change how much noise is needed to maintain a common privacy upper bound. This survey examines which effects can be distinguished in published comparisons and tests selected comparisons under controlled conditions.

## Literature evidence

Start with `evidence/consolidated_evidence.csv` in the research archive. Each row describes one of the 70 reports in the synthesis. To compare two reports, look first at their participation rules and experimental comparators, then at the clipping operation, protected unit, observer and privacy accounting. The five groups in Table V of the article summarize these comparisons. The screening records document how reports were assessed for inclusion.

## Controlled experiments

The archive contains training and analysis scripts, experimental settings and saved results. The handwritten-digit experiments examine how client partitions, clipping and training duration affect learning. The smartphone activity-recognition experiment compares invitation policies at fixed noise and after noise is recalibrated to match a common worst-client privacy upper bound.

For the MNIST training-duration comparison, start with `mnist/summary.txt`. For the activity-recognition results in Fig. 5, start with `har/crossed/contrasts.csv`. Accuracy differences in that file are expressed in percentage points. The accompanying protocols describe the runs and how to obtain the original datasets.

## Download

Download `dp-fl-heterogeneity-survey-v1.zip` from the Assets section of the v1 release. Extract it once to access the evidence tables, experiment folders and reproduction instructions.
