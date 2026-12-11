# I662E Data Science Practical Exercise II — Optional Self-Study Materials

Welcome! This folder is a **self-paced, modular reference library** covering the core Python Data Science foundations.
Because these fundamentals are provided as **optional study materials** (for independent study at your own pace), every notebook is designed so you can understand everything **without needing to ask anyone**:

- **Plain-English explanations first:** Every concept, model, statistical test, and function parameter is explained in simple everyday language before showing code.
- **100% runnable offline:** All datasets are bundled inside `data/` — no internet downloads or manual file-path edits needed.
- **Step-by-step practice with instant checks:**
  - Short **Try It Yourself** prompts inside tutorials include a clickable **`Click to check your answer`** toggle right underneath.
  - End-of-module exercises progress from **Level 1 (Warm-Up)** → **Level 2 (Guided fill-in-the-blank + `assert` self-check)** → **Level 3 (Challenge)**, with full step-by-step solutions and common-mistake notes in `solutions/`.

---

## Module Roadmap

| # | Notebook | Core Topics Covered | Est. Time | Dataset(s) | Solution |
|---|---|---|---|---|---|
| **01** | [`01_NumPy_Essentials.ipynb`](01_NumPy_Essentials.ipynb) | `ndarray` vs Python list, `shape`/`dtype`, slicing, vectorized math, boolean filtering, `np.where`, `axis=0` vs `axis=1`, `np.nanmean`, copy vs view | 25–30 min | Synthetic arrays | [`01_NumPy_Essentials_Solution.ipynb`](solutions/01_NumPy_Essentials_Solution.ipynb) |
| **02** | [`02_Pandas_Data_Wrangling.ipynb`](02_Pandas_Data_Wrangling.ipynb) | `Series` vs `DataFrame`, `read_csv`/`to_csv`, `loc` vs `iloc`, filtering (`&`, `isin`, `between`), missing values (`dropna(subset)`), `.str`/`.dt`, `groupby` + `reset_index` + `unstack`, `merge` (`suffixes`), `.abs`/`.idxmin`/`.idxmax` | 45–60 min | Mini HR table + `penguins.csv` | [`02_Pandas_Data_Wrangling_Solution.ipynb`](solutions/02_Pandas_Data_Wrangling_Solution.ipynb) |
| **03** | [`03_Data_Visualization.ipynb`](03_Data_Visualization.ipynb) | Chart selection guide, Matplotlib vs Seaborn, hist/KDE, boxplot, count/bar plot, `pd.cut`, line/scatter/regplot, `pivot_table` & heatmaps, `plt.subplots`, annotations, `savefig` | 35–45 min | `titanic.csv` + `penguins.csv` | [`03_Data_Visualization_Solution.ipynb`](solutions/03_Data_Visualization_Solution.ipynb) |
| **04** | [`04_EDA_Workflow_Netflix.ipynb`](04_EDA_Workflow_Netflix.ipynb) | 5-step practical EDA workflow: data profiling, smart missing-value strategies, cleaning dates/mixed units, **IQR outlier detection**, writing insights | 40–50 min | `netflix_titles.csv` | [`04_EDA_Workflow_Netflix_Solution.ipynb`](solutions/04_EDA_Workflow_Netflix_Solution.ipynb) |
| **05** | [`05_Statistical_Analysis_Wine.ipynb`](05_Statistical_Analysis_Wine.ipynb) | Descriptive stats & 95% CIs, Pearson vs Spearman correlation, plain-English guide to 1-sample / Welch 2-sample / paired $t$-tests (`alternative=`) & Chi-square, **Cohen's $d$ effect size**, **OLS Linear Regression** | 45–55 min | `winequality-red.csv` | [`05_Statistical_Analysis_Wine_Solution.ipynb`](solutions/05_Statistical_Analysis_Wine_Solution.ipynb) |
| **06** | [`06_Machine_Learning_Pipelines.ipynb`](06_Machine_Learning_Pipelines.ipynb) | Leak-free Scikit-Learn `Pipeline`, `SimpleImputer`, `OneHotEncoder` & `ColumnTransformer`, Classification (Logistic/KNN/DT/RF/SVC), Regression (Linear/SVR), Clustering (K-Means + Elbow, Hierarchical, DBSCAN), **PCA & t-SNE** | 55–65 min | `pokemon.csv` | [`06_Machine_Learning_Pipelines_Solution.ipynb`](solutions/06_Machine_Learning_Pipelines_Solution.ipynb) |
| **07** | [`07_Model_Evaluation_Metrics.ipynb`](07_Model_Evaluation_Metrics.ipynb) | Plain-English guide to Accuracy paradox, Confusion Matrix (`TP/TN/FP/FN`), Precision/Recall/F1, Log Loss, ROC/AUC & threshold tuning, Multi-class OvR ROC, MAE/RMSE/$R^2$, Residual plots, **k-Fold Cross-Validation** | 35–45 min | `breast_cancer`, `iris`, `pokemon.csv` | [`07_Model_Evaluation_Metrics_Solution.ipynb`](solutions/07_Model_Evaluation_Metrics_Solution.ipynb) |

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

---

## Bundled Datasets (`data/`)

| File | Rows × Cols | Description |
|---|---|---|
| `penguins.csv` | 344 × 7 | Body measurements (`bill`, `flipper`, `body_mass_g`, `sex`) of 3 penguin species across 3 Antarctic islands |
| `titanic.csv` | 891 × 15 | Passenger demographics, ticket class, fare, and survival outcome (`0` / `1`) |
| `netflix_titles.csv` | 8,807 × 12 | Movies and TV Shows on Netflix (`country`, `date_added`, `release_year`, `rating`, `duration`) |
| `winequality-red.csv` | 1,599 × 12 | Physicochemical lab tests (`alcohol`, `volatile acidity`, `pH`, etc.) and sensory `quality` score (3–8) |
| `pokemon.csv` | 801 × 41 | Combat stats (`hp`, `attack`, `defense`, `speed`, `base_total`), `type1`/`type2`, size, and `is_legendary` |

---

## Environment Setup (Automatic Inside Every Notebook!)

Every notebook begins with an **auto-install cell**:

```python
%pip install -q -r requirements.txt
```

Simply open this `Optional_Materials/` folder in **VS Code** or **JupyterLab**, select your Python kernel in the top-right corner, and run cells from top to bottom (`Shift + Enter`) — any missing libraries will be installed automatically into your active kernel!

*(Optional: if you prefer installing via terminal beforehand, you can also run `pip install -r requirements.txt`.)*

---

## Common Troubleshooting (If You Get Stuck)

1. **`NameError: name 'df' is not defined` (or `np` / `pd` is not defined):**
   - Jupyter runs cells one by one in memory. If you jump straight to the middle of a notebook without running the top setup cells first, variables won't exist yet!
   - **Fix:** Click **Run All** at the top (or run cells in order from Cell 1 downward using `Shift + Enter`).
2. **`ModuleNotFoundError: No module named 'seaborn'` (even after `pip install`):**
   - Your notebook is connected to a *different* Python environment than the terminal where you ran `pip install`.
   - **Fix:** Click the **Kernel / Python version button in the top-right corner** of VS Code / JupyterLab and pick the environment where you installed the packages (or run `!pip install seaborn` inside a notebook cell).
3. **`SyntaxError` or `TypeError` on `___` inside Practice Problems:**
   - **Level 2 Guided Practice** cells intentionally contain `___` blanks for you to replace with your own code! Fill in every `___` before running that cell and its Self-Check cell.
4. **How to study effectively on your own:**
   - Read the plain-English explanation above each code cell → run the cell (`Shift + Enter`) → try changing a number or column name to see what happens → complete **Level 1 & Level 2** using the built-in `assert` checks → try **Level 3** → review `solutions/` to compare both your code and your reasoning!

---

## Folder Layout

```text
Optional_Materials/
├── README.md                            <-- You are here
├── requirements.txt
├── 01_NumPy_Essentials.ipynb
├── 02_Pandas_Data_Wrangling.ipynb
├── 03_Data_Visualization.ipynb
├── 04_EDA_Workflow_Netflix.ipynb
├── 05_Statistical_Analysis_Wine.ipynb
├── 06_Machine_Learning_Pipelines.ipynb
├── 07_Model_Evaluation_Metrics.ipynb
├── data/                                <-- Bundled local CSVs (works 100% offline!)
│   ├── netflix_titles.csv
│   ├── penguins.csv
│   ├── pokemon.csv
│   ├── titanic.csv
│   └── winequality-red.csv
└── solutions/                           <-- Step-by-step worked solutions & pitfall notes
    ├── 01_NumPy_Essentials_Solution.ipynb
    ├── 02_Pandas_Data_Wrangling_Solution.ipynb
    ├── 03_Data_Visualization_Solution.ipynb
    ├── 04_EDA_Workflow_Netflix_Solution.ipynb
    ├── 05_Statistical_Analysis_Wine_Solution.ipynb
    ├── 06_Machine_Learning_Pipelines_Solution.ipynb
    └── 07_Model_Evaluation_Metrics_Solution.ipynb
```
