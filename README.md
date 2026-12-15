# CMP6202-coursework
Predicting video game hits from pre-release information

Can a game's platform, genre, publisher and release year predict whether it will sell 1 million copies or more? This repository cleans the Video Game Sales dataset, explores it, and trains three classifiers using only information known before a game is released. On 3,250 titles never seen in training, the best model (HistGradientBoosting) reaches a PR-AUC of 0.453 (95% CI 0.404–0.503). A no-skill baseline scores 0.127.

Results

Test set: 3,250 unseen titles, 12.7% hits. Each model uses the decision threshold chosen on the training data.

Model	PR-AUC	ROC-AUC	Precision	Recall	F1
Dummy (no skill)	0.127	0.500	0.000	0.000	0.000
Logistic Regression	0.397	0.817	0.371	0.596	0.457
Random Forest	0.448	0.844	0.368	0.705	0.483
HistGradientBoosting	0.453	0.841	0.421	0.569	0.484

Publisher is the most useful input (permutation importance 0.244), followed by platform (0.138), genre (0.093) and year (0.075).

Dataset
Source: Video Game Sales by Gregory Smith (2016), scraped from VGChartz and published on Kaggle at https://www.kaggle.com/datasets/gregorut/videogamesales. It has 16,598 rows and 11 columns.
Licence: the identical file is archived on Zenodo (https://doi.org/10.5281/zenodo.5898311) under CC BY 4.0, so it is included here with attribution.
data/raw/vgsales.csv is the original file, unchanged. data/processed/vgsales_cleaned.csv is written by the notebook (16,248 rows).
Repository structure
CMP6202-coursework/
├── data/
│   ├── raw/vgsales.csv                  original dataset (unchanged)
│   └── processed/vgsales_cleaned.csv    cleaned data, written by the notebook
├── figures/                             Figure 7 of the report, written by the notebook
├── notebooks/
│   └── hit_model.ipynb                  all code: cleaning, EDA numbers, models, evaluation
├── requirements.txt                     exact package versions
└── README.md
Requirements
Python 3.12 or newer (developed on Python 3.13).
The packages in requirements.txt: numpy 2.5.3, pandas 3.0.5, scikit-learn 1.9.1, scipy 1.18.1, matplotlib 3.11.2 and ipykernel.
VS Code with the Python and Jupyter extensions, or any Jupyter environment.
Setup

Clone the repository:

git clone https://github.com/FIYABOH/CMP6202-coursework.git
cd CMP6202-coursework

Windows (PowerShell):

py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt

If PowerShell blocks the activation script, run Set-ExecutionPolicy -Scope CurrentUser RemoteSigned once, then activate again.

macOS or Linux (Terminal):

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

If python3 --version shows a version older than 3.12, use python3.13 in the first line instead.

Running the code
Open the CMP6202-coursework folder in VS Code, then open notebooks/hit_model.ipynb.
Click Select Kernel (top right) and choose the .venv environment.
Choose Restart and then Run All.

The notebook reads ../data/raw/vgsales.csv, so it must run from inside the notebooks folder, which VS Code does by default. The tuning step (Step 7) takes by far the longest.

What the notebook does
Step	What it does	Main output
1. Imports and settings	Loads the libraries and sets the random seed (42), the four input features and the grouped 5-fold splitter	–
2. Load and clean	Removes 2 duplicate listings, drops releases from 2016 onwards (their sales were still being counted), clears an impossible DS release date, fills missing publishers and defines the target, Hit = 1 if global sales ≥ 1 million	16,248 rows, 12.7% hits
3. Train/test split	Takes the first fold of a stratified split grouped by title, so no game appears in both sets	12,998 train / 3,250 test titles, 0 shared
4. Feature builder	GameFeatureBuilder fills missing years from the platform median and adds Platform_Age and Publisher_Titles_Log, learning only from training data	–
EDA numbers	Prints the training-set numbers behind Figures 1–5 of the report	Tables of hit rates and counts
5. Pipelines	build() chains the feature builder, an encoder and a classifier for Logistic Regression, Random Forest and HistGradientBoosting	–
6. Baseline comparison	Cross-validates each model with and without the engineered features and target-encoded publisher	CV PR-AUC table
7. Tuning	Runs GridSearchCV (Logistic Regression) and RandomizedSearchCV (Random Forest, HistGradientBoosting), choosing settings by PR-AUC	Best settings; HistGradientBoosting CV PR-AUC 0.458
8. Thresholds	Picks each model's threshold for the best F1 on out-of-fold training predictions	0.22, 0.20 and 0.27
9. Test evaluation	Scores each tuned model once on the test set and draws the precision–recall and ROC curves	Results table, confusion matrix, figures/fig7_pr_roc_curves.png
10. Extra checks	Bootstrap 95% confidence intervals, permutation importance, and a check that trains on games up to 2011 and tests on 2012–2015	Confidence intervals, importance, later-years PR-AUC
Reproducibility
Every split, search and model uses random_state = 42, so repeated runs give the same results.
Different computers can differ in the last decimal place because of floating-point arithmetic. For example, the tuned HistGradientBoosting CV PR-AUC is 0.458 on one machine and 0.459 on another.
The raw CSV is included, so the notebook runs without a Kaggle account.
How data leakage was avoided
Rank and all the sales columns are left out of the features, because they contain or sort by the target.
The split is grouped by title, so a game's versions on different platforms stay on the same side.
Imputation values, encoders, tuning, thresholds and EDA all use the training set only. The test set is used once, at the end.
Releases from 2016 onwards are removed, because their sales totals were incomplete when the data was collected.
