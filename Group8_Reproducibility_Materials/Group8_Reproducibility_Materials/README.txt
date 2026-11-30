SEIS 763 — Group 8: Research Reproducibility Materials
Predicting Bank Return on Assets One Year Ahead

Purpose
-------
Shared technical starting point for teammates to inspect, reproduce, and improve
our initial FDIC bank ROA experiments. This package does not determine the
team's final research choices. The research write-up is shared separately.

What's included
---------------
main notebook.html   Executed notebook; open in a browser to inspect saved results
main notebook.ipynb  Jupyter notebook for running the experiments yourself
data/                14 original FDIC Q4 CSV files (2011–2024)
utils/               Experiment, validation, and audit Python scripts
utils/requirements.txt  Python dependencies

Quick review (no rerun needed)
------------------------------
Open "main notebook.html" in a browser. Review the experimental workflow,
validation protocol, model comparisons, and saved results without training.

To rerun the research
---------------------
1. Unzip the archive, and open a terminal in the extracted folder.
2. Install dependencies:
     python -m pip install -r utils/requirements.txt
3. Launch Jupyter:
     python -m jupyter notebook "main notebook.ipynb"
4. In Jupyter, choose Run All.

The notebook reads the 14 included CSV files and runs 11 comparison methods.
It uses 2011–2023 predictors and next-year ROA targets through 2024.
Full-sample Kernel PCA is computationally intensive and can take over an hour
on a suitable machine. The notebook's outputs can be read in HTML first.

Optional command-line run (from the extracted folder):
     python -m utils.full_rebuild_v17 --mode full --work-dir ../Group8_Independent_Full_Retrain

Notes
-----
- Use year-t financial variables to predict the same bank's year-(t+1) ROA.
- Five chronological outer years (2019–2023), each with five historical inner
  folds and a one-predictor-year gap; MAE is the primary performance metric.
- Do not merge 2025 outcomes into this evaluation protocol.
- Results apply to banks with consecutive-year matches; they are not causal.
- Feel free to review the code and propose methods, corrections, or experiments.
