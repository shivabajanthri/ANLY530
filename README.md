# Flaky Test Prediction: A Machine Learning Study Using the FlakeFlagger Data

ANLY 530 conference-paper project. A flaky test passes and fails on the same code. This project asks whether simple machine learning models can rank tests by their risk of being flaky after a single run, so a team knows which tests to recheck first, and whether they beat the rule "rerun the slowest tests first".

## Research questions

- **RQ1:** How well can a model predict flaky tests, within the dataset and on projects it has never seen?
- **RQ2:** Which test characteristics does the model rely on most?
- **RQ3:** How does the type of test information used affect flaky test prediction on new projects?

## Data

FlakeFlagger dataset (Alshammari et al., 2021): 22,236 test methods from 24 open-source Java projects, 811 of them flaky. It is public under a BSD 3-Clause license:
<https://github.com/AlshammariA/FlakeFlagger>

Two files are used, both read directly from the authors' repository by the notebooks:

- `processed_data.csv`: test features and the flaky label
- `processed_data_with_vocabulary_per_test.csv`: words in each test's source code

No data is stored in this repository, and the data contain no personal information.

## How to run

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in the `notebooks/` folder in order, with "Run All". Each prints its package versions in the first code cell.

| Notebook | What it does | Run time |
|---|---|---|
| `01_exploration_and_feasibility.ipynb` | Data exploration, leakage checks, fold design, baseline checks | about 1 minute |
| `02_models_and_evaluation.ipynb` | RQ1 to RQ3 on five folds, and a check on 25 project groupings | about 20 minutes |
| `03_final_evaluation.ipynb` | Leave-one-project-out testing with the model picked inside training, bootstrap intervals, top code words | about 15 minutes |

## Where each result in the paper comes from

All tables and charts appear in the notebook outputs. The notebooks say *seen* and *unseen* projects; the paper and slides call them *known* and *new* projects.

| Paper | Notebook section |
|---|---|
| Data facts in Section 3 (missing values, near copies, flaky rates) | 01, and 02 "Data preparation" |
| Table 2 (RQ1) | 02 "RQ1: Seen and unseen projects" |
| Figure 1 (RQ2) | 02 "RQ2: What the model relies on" |
| Table 3 (RQ3) | 02 "RQ3" and "Check on 25 project groupings" |
| Figure 2 | 02 "Check on 25 project groupings" |
| Table 4 | 03 "Bootstrap intervals" |
| Figure 3, per-project results, sign test, flaky tests found | 03 "Combined model against the rule" |
| Table 5 (top 12 words) | 03 "Code words linked to flaky tests" |
| Slide 3, panel A | 02 "RQ3" (known projects) and 03 "Bootstrap intervals" (each project) |
| Slide 3, panel B | 02 "RQ3" and "Check on 25 project groupings", and 03 "Bootstrap intervals" |

## Method in brief

- **Features:** 16 measurements (8 test-smell flags, test size, coverage, run time, code changes in the last 100 commits, third-party libraries), each measure's percentile within its own project, and the words in each test's code (TF-IDF, every word found in at least five training tests).
- **Baselines:** random ranking, the rule "rerun the slowest tests first", and logistic regression.
- **Models:** logistic regression, a decision tree (depth 4), a random forest, and gradient boosting, plus a logistic regression on code words. The combined model averages the rankings of a measurement model and the code-word model.
- **Validation:** stratified grouped 5-fold cross-validation (seed 0) for unseen projects (whole projects held out) and seen projects (whole test classes held out); 25 repeated project groupings (seeds 0 to 4); and leave-one-project-out testing, where the measurement model is picked inside the training projects.
- **Metrics:** PR-AUC, and the share of flaky tests found when each project reruns its own riskiest 10% of tests. Leave-one-project-out results use 95% bootstrap intervals over projects (2,000 resamples, seed 0).
- **Leakage controls:** filling, scaling, TF-IDF, and tuning are fitted inside pipelines on training data only; percentile features use feature values, never labels; holding out whole projects keeps most near-copies of a test (655 of 687 groups) on one side of a split.
- **Projects with no flaky tests:** jimfs has none. It stays in training; it has no PR-AUC when held out alone and spends its rerun budget without finds.

## Reproducibility and nondeterminism

- `requirements.txt` pins the package versions used. Install them to get the same numbers.
- All seeds are fixed, and random numbers come from NumPy's `RandomState`.

## Limitations

All projects are open-source Java projects captured at one point in time, so time-aware splits are not possible. Some flaky labels may be wrong, seven projects have only one to four flaky tests, and with 24 projects the results on new projects vary widely.

## Contribution statement

Individual study. I designed the study, prepared the data, wrote the code and notebooks, and wrote the reports.

## Data citation

Alshammari, A., Morris, C., Hilton, M., & Bell, J. (2021). FlakeFlagger: Predicting flakiness without rerunning tests. In *2021 IEEE/ACM 43rd International Conference on Software Engineering (ICSE)* (pp. 1572-1584). IEEE. https://doi.org/10.1109/ICSE43902.2021.00140
