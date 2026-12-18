# Novelty check (Step 1)

Date: 2026-12-18
Status: draft. Papers marked "team notes" were summarised in `Paper_No.docx`; I have not re-read them here. ARAE was read in full from the publisher page.

## Gap statement

No paper reviewed so far measures, for a benign-only residual autoencoder, all of the following together: (1) calibration of a frozen benign-quantile threshold, (2) the gap between that threshold and label-tuned thresholds, (3) behaviour at low attack prevalence in false alerts per 100,000 flows, and (4) how contaminated recalibration windows move the threshold.

This line stays provisional until [1], [3], [8], [9] and [11] are read.

## Comparison table

| Paper | Detector and data | How the threshold is set | Prevalence | Noise, masking, evasion | Drift, recalibration, contamination | Source |
| --- | --- | --- | --- | --- | --- | --- |
| ARAE (Yin and Kyei, J. Cyber Security 2025) [2] | Attention variational AE; KDDCup99, NSL-KDD, UNSW-NB15, CIC-IDS2017; 70/30 stratified split | Calibrated on test data by maximising F1 | Natural ratios (UNSW 10%, CIC 16.77%); AUROC, precision, recall, F1 only | None | None; offline only, streaming left as future work | Read in full |
| ASRAE (drift-adaptive RAE, Int. J. Information Security 2026) | RAE with attention, drift detection, adversarial training, few-shot; UNSW-NB15 (detailed tests), CIC-IDS2017, CSE-CIC-IDS2018 | Mean plus 3 standard deviations over a sliding window of 1,000 recent errors | None; ROC-AUC and per-attack TPR | FGSM and PGD evasion; no random noise or masking | Synthetic 5% feature shift; threshold recalibration not ablated separately; contamination acknowledged, not measured | Team notes |
| Zaro [10] (arXiv 2611.00713) | Flow-based detectors on corrected CIC-IDS2017 and a second dataset | Benign validation 99th percentile (fixed 1% false positive rate) | No prevalence sweep; 1% alert budget is the main metric | Gradient, SimBA and MILP attacks on attacker-controllable features | Temporal 70/30 split; benign false positive rate rises from 1% to about 1.4 to 1.6% | Team notes |
| ZeroDayDetectAI (2026) | Ensemble AE plus clustering; CIC-IDS2017, PortScan held out | Benign validation 99.5th percentile, fixed | Test set is about 64% attack | None | None | Team notes |
| Bunzel and Siwakoti [7] (arXiv 2607.01194) | Detects evasion against AE-based NIDS | FPC: clean 99th percentile; RLD threshold source not stated | 50:50 clean to adversarial | Masked FGSM only, frozen thresholds | None | Team notes |
| Tomás et al. [6] (CNSM 2026) | Single AE on microservice data | Benign percentile, tuned with labels | Not studied | White-box and black-box evasion, frozen thresholds | Natural temporal windows; poisoning measured by false positives, not recall | Team notes |

## What each reviewed paper leaves open

- Only [10] uses a label-free benign-quantile threshold with a temporal split and several seeds; our work differs by focusing on the RAE, a prevalence sweep, contaminated recalibration windows, and frozen versus recalibrated policies.
- ASRAE adapts the model and the threshold together; our question is the threshold policy alone, which it does not ablate.
- ARAE and ZeroDayDetectAI report numbers that depend on test labels or on a high attack share, so they cannot answer the deployment questions above.

## Claims we must not make

- "First drift-aware RAE" (ASRAE exists).
- "First label-free quantile threshold" ([10] and ZeroDayDetectAI use one).
- "20% contamination is the worst case" (Wednesday has 35.9% attacks and Friday 26.3% in the corrected CIC-IDS2017).

## Cautions when citing

- [10]: the authors state AI assistance in code and manuscript; rerun any number before using it.
- ZeroDayDetectAI: data and code only on request; its false positive rate (2.4%) conflicts with its own confusion matrix (5.1%). Cite figures as "reported".
- [3] and [11]: not found when searched; check publisher pages before keeping them in the reference list.

## Still to read

| Reference | Status |
| --- | --- |
| [1] Ijaz, Jan, Koo (seed RAE paper) | Not read |
| [8] Madani and Vlajic | Not read |
| [9] Verkerken et al. | Not read |
| [3] Hu, Yao, Hou | Not found; check DOI on publisher site |
| [11] Abildaeva et al. | Not found; check MDPI Information |
| Engelen et al., CICIDS2017 corrections (2021) | Not read; cite for the dataset |

## Decision

Gate result: gap still holds as stated above, pending the five unread papers. Update this line after reading them.
