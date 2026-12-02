# Historical notebook audit — 3 December 2026

## Evidence and preservation

Inspected `TheMoviesNotebook.ipynb`: 227 cells, 147 code cells; language metadata Python 3.8.12. No model `fit`, `train_test_split` or fitted `Pipeline` call is present in the saved code. This audit changes documentation only. The notebook and all of its saved outputs are preserved byte-for-byte.

The original data file `IMDb_movies.csv`, a dataset revision/hash, exact package environment, execution manifest and a repository-wide license are missing. Python metadata identifies an old notebook environment; it does not establish that the notebook is executable today.

## Findings

| Finding | Consequence | Current disposition |
| --- | --- | --- |
| Candidate `X` and `y` are constructed, but no estimator is fitted or evaluated | The saved project is EDA and feature preparation, not a validated prediction system | README scope corrected |
| `income_success` uses the full-data mean of `log1p_worlwide_gross_income` | The label is dataset-relative; a future held-out evaluation must not let test composition define its target rule | Historical definition retained and clearly described |
| Candidate features include `votes` and `avg_vote` | Those observations occur after release and cannot support a pre-release feature-availability assumption | Prediction-time limitation documented |
| Gross income is used as the success proxy | Revenue does not establish profitability or business impact | No commercial-outcome claim |
| Correlations are discussed by actor/director/company | Association alone does not establish causal effects; confounding and sparse categories remain | No causal attribution added |

The archive's contents do not establish a relationship to any commercial employment project. Treat the notebook as its own evidence item unless original project records prove otherwise.

## If a reconstruction becomes useful

A new reconstruction should live in a separate dated directory or branch and preserve the original notebook. First recover the source snapshot and terms. Define whether the question is retrospective explanation or a forecast made before release. Select features available at that decision time, freeze target semantics, split before fitting transformations and compare simple baselines under a declared temporal or otherwise justified holdout.

Acceptance criteria: original notebook hash unchanged; data provenance and permissible use documented; preprocessing fitted on training data only; no post-outcome fields used for a pre-release task; independently computed metrics linked to saved predictions. Do not relabel new work as an experiment completed in the historical period.

A full rebuild is lower priority than making the existing applied-AI and research repositories inspectable. No model retraining or new quantitative result was produced for this audit.
