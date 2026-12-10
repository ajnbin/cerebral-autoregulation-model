# Cerebral Autoregulation Model

Code, model and results of my project work PA2 (HS26, ZHAW). The work has three parts:

1. **Implementation** of the mathematical model of intracranial dynamics and cerebral autoregulation by Ursino and Lodi in Vensim, and replication of the figures from the original paper.
2. **Understanding autoregulation** through simulations of changes in arterial pressure and of pressure-volume tests.
3. **Data analysis.** The model is fitted to head-up tilt data from control and diabetic subjects, and the fitted parameters are compared between the groups.

## Repository structure

| Folder / file | Content |
|---|---|
| `ursino_replication/` | Vensim model (.mdl), simulation runs and figures of the replication |
| `Data_Diabetes/model/` | Vensim model used for fitting the subject data |
| `Data_Diabetes/Subject data files/` | Preprocessed input data for each subject (Excel) |
| `Data_Diabetes/Preprocessing plots/` | Plots from preprocessing and subject selection |
| `Data_Diabetes/optimisation_results/` | Optimised parameters and fit results for each subject |
| `1_subject_selection.ipynb` | Selection of the subjects based on the length of rest and tilt |
| `2_preprocessing.ipynb` | Preprocessing of one subject (set `SUBJECT` in the first cell) |
| `3_group_comparison.ipynb` | Comparison of control and diabetic parameters (Mann–Whitney U test, Holm correction) |

## Data

The raw data are not included. They come from the openly available PhysioNet dataset *Cerebral Vasoregulation in Diabetes* (v1.0.0):
https://physionet.org/content/cerebral-vasoreg-diabetes/1.0.0/

Download the dataset and adjust the data path in the notebooks.

## Method in short

- **Preprocessing:** mean of left and right MCA velocity, 1 s means and a 5 s centered moving average, arterial pressure corrected to brain level during tilt (assumed heart-to-brain distance 30 cm).
- **Fitting:** four parameters (G, τ, C_an, k_E) optimised in Vensim for each subject on the relative change of cerebral blood flow velocity.
- **Comparison:** 21 subjects (11 control, 10 diabetic).

## Requirements

- Vensim (with optimisation, for example Vensim PLE Plus or DSS)
- Python 3 with Jupyter, numpy, pandas, scipy and matplotlib

## Reference

Ursino M, Lodi CA. A simple mathematical model of the interaction between intracranial pressure and cerebral hemodynamics. *J Appl Physiol* 1997;82:1256–1269.

## Author

Ajna Binaki, ZHAW, 2026
