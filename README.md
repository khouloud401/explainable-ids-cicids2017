# Explainable Intrusion Detection on CIC-IDS2017

Machine-learning project for cybersecurity (TEK-UP). We train three detectors (Logistic Regression, Random Forest, XGBoost), explain them with permutation importance and SHAP, and ask one question:

> **Does the model learn attack behavior, or particularities of the dataset?**

Everything (code, results, report) is in one notebook: [`Explainable_Intrusion_Detection.ipynb`](Explainable_Intrusion_Detection.ipynb).

## Main results

Test set: 542,588 flows (16.8% attacks), used once. Random PR-AUC level = 0.168.

| Model | Precision | Recall | F1 | PR-AUC | False alarms | Missed attacks |
|---|---|---|---|---|---|---|
| Logistic Regression | 0.647 | 0.861 | 0.739 | 0.760 | 43,006 | 12,677 |
| Random Forest | 0.998 | 0.994 | 0.996 | 1.000 | 166 | 577 |
| **XGBoost** | **0.999** | **0.997** | **0.998** | **1.000** | **134** | **252** |

Key findings:
- Ports (`Destination Port`, `Source Port`) and TCP window sizes (`Init_Win_bytes_*`) are among the most important features in all three importance measures. They identify the lab machines more than they describe an attack.
- Without these four features PR-AUC stays at 0.998 (the model mostly learned real traffic behavior), but errors are multiplied by about 27, mostly false alarms.
- Explanations are stable across three seeds and splits (Spearman 0.93, top-10 overlap 8 to 9 out of 10).
- Scores this high on one lab dataset overestimate what a new network would give (see Limits in the notebook, section 9).

## Repository content

| Path | Content |
|---|---|
| `Explainable_Intrusion_Detection.ipynb` | Full pipeline and report, with outputs |
| `requirements.txt` | Library versions used |
| `figures/` | SHAP summary plot and the five waterfall plots |
| `results/importances.csv` | Importance of each feature (internal, permutation, SHAP) |

## Data (not included)

CIC-IDS2017, Canadian Institute for Cybersecurity, University of New Brunswick. Download the labeled-flow CSV files from the official page https://www.unb.ca/cic/datasets/ids-2017.html and put the 8 CSV files in:

```
MyDrive/GeneratedLabelledFlows/TrafficLabelling/
```

Identifier columns (`Flow ID`, `Source IP`, `Destination IP`) are dropped, empty rows and duplicates are removed (details in section 2 of the notebook).

## How to run

1. Open the notebook in Google Colab and mount your Google Drive when asked.
2. Check that the CSV files are in the folder above.
3. **Exécution** (Runtime), then **Redémarrer et tout exécuter** (Restart and run all).
4. Expected duration: about 70 minutes on CPU. Models and results are saved in `MyDrive/ids_models/`.

## Reproducibility

- Seeds: 42 (main experiment); 42, 7 and 123 (stability test). Tree models gave identical results in two full runs; Logistic Regression varied slightly (third decimal).
- Split: whole 1-minute blocks (`GroupShuffleSplit`), about 60 / 20 / 20, no leakage between neighboring flows.
- Test set used once for the final model comparison. Tuning uses `GroupKFold` over the same 1-minute blocks.
- Versions: see `requirements.txt` (Python 3.13).

## Limits

One dataset, five days, one lab; labeling errors and a duplicated column (`Fwd Header Length.1`) in CIC-IDS2017; correlated features; SHAP computed on 2,000 flows; very rare attack families. Full discussion in section 9 of the notebook.

## Authors and contributions

| Member | Contribution |
|---|---|
| slatni ferdaows | data cleaning, split, Logistic Regression, report sections 1 to 4 |
| khouloud bahri & eya rabhi |  Random Forest, XGBoost, SHAP, audit, stability |


## References

- Sharafaldin, I., Lashkari, A. H., Ghorbani, A. A. (2018). *Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization.* ICISSP.
- Lundberg, Lee (2017). *A Unified Approach to Interpreting Model Predictions.* NeurIPS.
- Engelen, G., Rimmer, V., Joosen, W. (2021). *Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study.* IEEE SPW, pp. 7-12. https://doi.org/10.1109/SPW53761.2021.00009
- Lanvin, M. et al. (2023). *Errors in the CICIDS2017 Dataset and the Significant Differences in Detection Performances It Makes.* CRiSIS 2022, Springer. https://doi.org/10.1007/978-3-031-31108-6_2
