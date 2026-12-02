Predicting Bank Return on Assets One Year Ahead
SEIS 763 Machine Learning | Group 8
Denny Hoang, Linkai Li, and Uchenna Obidiegwu
University of St. Thomas

Project overview
----------------
We use each bank's fourth-quarter financial data to predict its return
on assets (ROA) one year later. We compare 11 forecasting methods using
FDIC BankFind Suite data from 2011 through 2024. The historical tests
use 2019–2023 financials to predict 2020–2024 ROA.

The persistence baseline uses each bank's current ROA as its forecast
for the next year. It had the lowest mean absolute error (MAE) at
0.4520 ROA percentage points. Ridge was the best fitted model at
0.4629 percentage points. These scores average the five yearly MAEs
with equal weight.

Where to find the files
-----------------------
At the top of the repository:
  project report.pdf    Final report with methods, results, and limitations
  README.txt            Project overview and run instructions

Inside the nested Group8_Reproducibility_Materials folder:
  main notebook.ipynb   Jupyter notebook for reproducing the experiments
  main notebook.html    Notebook export with saved results
  data/                 14 original FDIC fourth-quarter CSV files
  utils/                Python scripts, tests, and requirements.txt

View the results
----------------
Open "project report.pdf" for the findings. To see the saved notebook
outputs, open "main notebook.html" in a browser.

Run the notebook
----------------
1. Open a terminal in the inner folder that contains "main notebook.ipynb",
   data/, and utils/. In VS Code, right-click that folder and select
   "Open in Integrated Terminal."
2. Use Python 3.12 and install the dependencies:

   python -m pip install -r utils/requirements.txt

3. Open the notebook:

   python -m jupyter notebook "main notebook.ipynb"

4. In Jupyter, restart the kernel and run all cells from top to bottom.

The full run can take several hours, mainly because of Kernel PCA.
The notebook saves results and checkpoints in a sibling folder named
Group8_Independent_Full_Retrain, next to the folder containing the notebook.

Quick verification
------------------
From the same folder as the notebook, run:

   python -m utils.full_rebuild_v17 --mode smoke

This checks the source data, verifies the historical train and test splits,
and runs numerical tests for Kernel PCA.