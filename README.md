# Historical Movie Data Exploration

An early notebook exploring an IMDb-style movie table through data cleaning, visualisation, correlations and feature preparation. The repository is preserved as a historical learning record and is not representative of the full scope of my current research-engineering work.

[Read the original notebook](TheMoviesNotebook.ipynb) · [Read the 3 December 2026 audit](AUDIT.md)

## What the notebook contains

- Loading `IMDb_movies.csv` and examining missing values and column types.
- Cleaning monetary and categorical fields, handling missing gross-income records and creating transformed variables.
- Exploratory questions about budgets, votes, genres, actors, directors and production companies.
- Correlation plots, categorical feature preparation and construction of a candidate feature matrix and target.

The saved notebook contains 227 cells, including 147 code cells. Its metadata records Python **3.8.12**. The original environment and package versions have not been recovered.

## What this archive does not demonstrate

The notebook creates `X` and `y`, but it contains no fitted predictive model, train/test split or held-out model evaluation. Importing scikit-learn and preparing features are not evidence that a prediction pipeline was trained or validated. The earlier README's broad “modeling” description overstated the saved implementation.

The `income_success` label is defined relative to the mean of log-transformed gross income across the available dataset. It is a dataset-relative exploratory label, not a verified commercial definition of profitability. Gross revenue is not profit. If developed into a predictive study, the target definition must be frozen before evaluating held-out examples.

`votes` and `avg_vote` are post-release observations. They cannot be treated as available predictors for a pre-release revenue/popularity task. A retrospective association study and a pre-release forecasting model require different features and evaluation protocols. Correlations in the notebook do not establish causal effects.

This public IMDb-style analysis is not evidence of a company deployment, proprietary-data project or measured commercial outcome.

## Reproduction and data

`IMDb_movies.csv` is not bundled. The precise dataset snapshot, provenance, usage terms, original dependency environment and execution order must be recovered before claiming a reproducible result. No new accuracy, revenue or model-performance claim is made here. The notebook was not rerun during this documentation audit, and its source and saved outputs remain unchanged.

No repository-wide code license has been established. Dataset access and code reuse rights must be checked separately. Do not add an arbitrary substitute dataset or a blanket license and describe it as the historical study.

## Portfolio use

Keep this as a historical example of exploratory data analysis and feature preparation. Current research and engineering projects should provide the primary application evidence. A full rebuild is optional and should follow a defined prediction-time question, a train-fitted preprocessing pipeline and an independent evaluation set.
