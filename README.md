# Predicting Bank Return on Assets One Year Ahead

**SEIS 763 Machine Learning · Group 8**  
Denny Hoang, Linkai Li, and Uchenna Obidiegwu  
University of St. Thomas

## Project overview

Can a model predict a bank’s next-year return on assets (ROA) more accurately than simply using the bank’s current ROA?

We compared 11 forecasting methods using 14 years of fourth-quarter financial data from FDIC BankFind Suite. We matched banks across consecutive years and used their 2019–2023 financials to forecast ROA for 2020–2024.

## Results

| Method | Average MAE |
|---|---:|
| Persistence baseline | 0.4520 percentage points |
| Ridge regression | 0.4629 percentage points |

Mean absolute error (MAE) measures how far the forecasts were from the actual ROA on average. The results weight each of the five test years equally.

The persistence baseline, which carries each bank’s current ROA forward one year, had the lowest average error. Ridge was the best fitted model. Using six selected inputs gave Ridge nearly the same accuracy as using all 22.

## Repository contents

| File or folder | Description |
|---|---|
| [`project report.pdf`](project%20report.pdf) | Final report with the methods, results, and limitations. |
| `main notebook.ipynb` | Jupyter notebook for reproducing the experiments. |
| `main notebook.html` | Notebook export with saved tables and figures. Open it in a browser to review the results. |
| `data/` | The 14 original FDIC fourth-quarter CSV files, covering 2011–2024. |
| `utils/` | Python scripts, tests, and dependencies. |

The report is at the top of the repository. Both notebook files, `data/`, and `utils/` are together in the inner `Group8_Reproducibility_Materials` folder.

## Run the notebook

Use Python 3.12. Open a terminal in the inner folder containing `main notebook.ipynb`, `data/`, and `utils/`, then run:

```bash
python -m pip install -r utils/requirements.txt
python -m jupyter notebook "main notebook.ipynb"
```

In Jupyter, restart the kernel and run all cells. The full run can take several hours because of Kernel PCA. Results and checkpoints are saved in `Group8_Independent_Full_Retrain`, next to the folder containing the notebook.

## Quick verification

From the same folder as the notebook, run:

```bash
python -m utils.full_rebuild_v17 --mode smoke
```

This checks the source data, verifies the historical train and test splits, and runs numerical tests for Kernel PCA.