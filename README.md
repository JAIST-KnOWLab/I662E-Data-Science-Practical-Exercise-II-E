# I662E Data Science Practical Exercise II (E) — Optional Self-Study Materials

Welcome! This repository is a **self-paced, modular reference library** covering core Python Data Science foundations, built to run **directly in Google Colab** with **zero local setup**.

- **1-Click Google Colab:** Every tutorial and solution opens directly in Google Colab — all required Python libraries are pre-installed, and datasets stream automatically from this repository.
- **Plain-English explanations:** Every concept, model, statistical test, and parameter is explained in simple everyday language before showing code.
- **Step-by-step practice with instant checks:**
  - Short **Try It Yourself** prompts inside tutorials include a clickable **`Click to check your answer`** toggle right underneath.
  - End-of-module exercises progress from **Level 1 (Warm-Up)** → **Level 2 (Guided templates + `assert` self-check)** → **Level 3 (Challenge)**, with full step-by-step worked solutions.

---

## Module Roadmap (Click to Open in Google Colab)

| # | Topic | Launch Tutorial | Core Topics Covered | Est. Time | Launch Solution |
|---|---|---|---|---|---|
| **01** | **NumPy Essentials** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/01_NumPy_Essentials.ipynb) | `ndarray` vs Python list, `shape`/`dtype`, slicing, vectorized math, boolean filtering, `np.where`, `axis=0` vs `axis=1`, `np.nanmean`, copy vs view | 25–30 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/01_NumPy_Essentials_Solution.ipynb) |
| **02** | **Pandas Data Wrangling** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/02_Pandas_Data_Wrangling.ipynb) | `Series` vs `DataFrame`, `read_csv`/`to_csv`, `loc` vs `iloc`, filtering (`&`, `isin`, `between`), missing values (`dropna(subset)`), `.str`/`.dt`, `groupby` + `reset_index` + `unstack`, `merge` (`suffixes`), `.abs`/`.idxmin`/`.idxmax` | 45–60 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/02_Pandas_Data_Wrangling_Solution.ipynb) |
| **03** | **Data Visualization** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/03_Data_Visualization.ipynb) | Chart selection guide, Matplotlib vs Seaborn, hist/KDE, boxplot, count/bar plot, `pd.cut`, line/scatter/regplot, `pivot_table` & heatmaps, `plt.subplots`, annotations, `savefig` | 35–45 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/03_Data_Visualization_Solution.ipynb) |
| **04** | **EDA Workflow (Netflix)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/04_EDA_Workflow_Netflix.ipynb) | 5-step practical EDA workflow: data profiling, smart missing-value strategies, cleaning dates/mixed units, **IQR outlier detection**, writing insights | 40–50 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/04_EDA_Workflow_Netflix_Solution.ipynb) |
| **05** | **Statistical Analysis (Wine)** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/05_Statistical_Analysis_Wine.ipynb) | Descriptive stats & 95% CIs, Pearson vs Spearman correlation, plain-English guide to 1-sample / Welch 2-sample / paired $t$-tests (`alternative=`) & Chi-square, **Cohen's $d$ effect size**, **OLS Linear Regression** | 45–55 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/05_Statistical_Analysis_Wine_Solution.ipynb) |
| **06** | **Machine Learning Pipelines** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/06_Machine_Learning_Pipelines.ipynb) | Leak-free Scikit-Learn `Pipeline`, `SimpleImputer`, `OneHotEncoder` & `ColumnTransformer`, Classification (Logistic/KNN/DT/RF/SVC), Regression (Linear/SVR), Clustering (K-Means + Elbow, Hierarchical, DBSCAN), **PCA & t-SNE** | 55–65 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/06_Machine_Learning_Pipelines_Solution.ipynb) |
| **07** | **Model Evaluation Metrics** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/07_Model_Evaluation_Metrics.ipynb) | Plain-English guide to Accuracy paradox, Confusion Matrix (`TP/TN/FP/FN`), Precision/Recall/F1, Log Loss, ROC/AUC & threshold tuning, Multi-class OvR ROC, MAE/RMSE/$R^2$, Residual plots, **k-Fold Cross-Validation** | 35–45 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/07_Model_Evaluation_Metrics_Solution.ipynb) |
| **08** | **Benchmark Data Validation & IAA** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/08_Benchmark_Data_Validation_IAA.ipynb) | Data validation (Cross-checking, Statistical checks, Expert review), 4-step IAA workflow, **Exact Match vs. IoU / Jaccard**, **Raw % Agreement vs. Cohen's $\kappa$**, **Fleiss' $\kappa$**, **Krippendorff's $\alpha$** (missing ratings), Adjudication into gold labels | 40–50 min | [![Solution](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JAIST-KnOWLab/I662E-Data-Science-Practical-Exercise-II-E/blob/main/solutions/08_Benchmark_Data_Validation_IAA_Solution.ipynb) |

---

## Which Module Should I Open? (Quick Routing)

You do **not** have to read every notebook from start to finish — jump straight to what you need:

- *"I am brand new to Python data libraries."* → Start with **01 → 02 → 03**.
- *"I know basic Python, but I get confused by `groupby`, `merge`, `unstack`, or missing data."* → Open **02**.
- *"I'm not sure which chart to draw, or how to put plots side-by-side."* → Open **03**.
- *"My dataset has messy text/dates, lots of `NaN`s, or extreme outliers."* → Open **04**.
- *"I don't understand $t$-tests, Chi-square, $p$-values, or effect sizes."* → Open **05**.
- *"I need a clean Scikit-Learn template for numeric + text columns without data leakage."* → Open **06** (especially Section 3!).
- *"My dataset is imbalanced (e.g., Stroke or Churn) and I don't know which metric to trust."* → Open **07**.
- *"I am building a benchmark dataset with multiple human annotators and need to validate data quality or measure agreement (IoU, Cohen's $\kappa$, Fleiss' $\kappa$, Krippendorff's $\alpha$)."* → Open **08**.

---

## How to Use in Google Colab (Zero Installation!)

1. **Click any `Open in Colab` button** above (or click the link posted on Moodle).
2. *(Optional but recommended)* Click **File → Save a copy in Drive** at the top-left of Google Colab so your own edits and practice answers are saved to your Google Drive.
3. **Run cells from top to bottom** by clicking a cell and pressing **`Shift + Enter`** (or click the Play `▶` button).
   - If Colab shows *"Warning: This notebook was not authored by Google"*, click **Run anyway**.
   - Every dataset in `data/` loads automatically over HTTPS — no file upload or `drive.mount()` needed!

---

## Common Troubleshooting in Google Colab

1. **`NameError: name 'df' is not defined` (or `np` / `pd` is not defined):**
   - Colab executes cells one by one in memory. If you jump straight to the middle of a notebook without running the top setup cell first, variables won't exist yet!
   - **Fix:** Click **Runtime → Run before** (or **Runtime → Run all**) in the top menu.
2. **`⏳ Replace None ...` message on Guided Practice / Self-Check cells:**
   - Practice cells safely default to `None` so **Runtime → Run all** never crashes! Follow the `# Template:` hints directly above each `None`, fill in your code, and re-run the cell and its Self-Check.
3. **Something looks out of sync after editing many cells:**
   - **Fix:** Click **Runtime → Restart session and run all** to get a clean run from Cell 1.

---

## Datasets Hosted in `data/`

| File | Rows × Cols | Description |
|---|---|---|
| `penguins.csv` | 344 × 7 | Body measurements (`bill`, `flipper`, `body_mass_g`, `sex`) of 3 penguin species across 3 Antarctic islands |
| `titanic.csv` | 891 × 15 | Passenger demographics, ticket class, fare, and survival outcome (`0` / `1`) |
| `netflix_titles.csv` | 8,807 × 12 | Movies and TV Shows on Netflix (`country`, `date_added`, `release_year`, `rating`, `duration`) |
| `winequality-red.csv` | 1,599 × 12 | Physicochemical lab tests (`alcohol`, `volatile acidity`, `pH`, etc.) and sensory `quality` score (3–8) |
| `pokemon.csv` | 801 × 41 | Combat stats (`hp`, `attack`, `defense`, `speed`, `base_total`), `type1`/`type2`, size, and `is_legendary` |
