# Predicting Household Power Peaks Across Seasons
This project predicts a household's average electricity demand one hour ahead and identifies hours that may have unusually high demand. It compares different forecasting methods and looks at how well they perform across seasons.

## What it Does
The project uses nearly four years of electricity measurements from one household in France. Minute level readings are converted into hourly averages, then used to make predictions based on past electricity use and calendar information.

Three approaches are compared:

- Persistence: Assumes the next hour will have the same demand as the previous hour.
- Ridge regression: Uses a linear model to make predictions.
- Gradient boosting: Uses decision trees to capture more complex patterns.

The data is split chronologically into training, validation, and test periods. Model settings and input features are selected using validation results. The final model uses recent electricity consumption and calendar features.

A high demand warning is triggered when the predicted demand exceeds 2.456 kW, the 90th-percentile threshold calculated from the training data.

This project is related to research on short term electricity load forecasting. For example, Gasparin, Lukovic, and Alippi (2019) explore different deep-learning approaches for predicting electricity demand one day ahead.

Rather than trying to reproduce their work, this project looks at a smaller question: how well can Ridge regression and gradient boosting predict household electricity demand one hour ahead, and how does their ability to identify high-demand hours change across seasons?


## Quick Start
1. Open `notebooks/electricity_forecasting.ipynb` in Google Colab.
2. Select a Python CPU runtime.
3. Run the notebook cells from top to bottom.

The notebook downloads the public dataset automatically, prepares the data, trains the models, and generates the evaluation results.

## Video Links
- Project demo: [4:32](https://drive.google.com/file/d/1GI0v5Rp9-vhAlEbkYR8i23H24yMhOUmT/view?usp=sharing)
- Technical walkthrough: [9:44](https://drive.google.com/file/d/1_xXCSd1C2k4qJ-3VZOK0TS4DWtipKHs9/view?usp=sharing)

## Evaluation
The data is split chronologically:
| Set | Period | Examples |
|---|---|---:|
| Training | December 23, 2006–November 30, 2008 | 16,633 |
| Validation | December 1, 2008–November 30, 2009 | 8,474 |
| Test | December 1, 2009–November 26, 2010 | 7,901 |

The high demand threshold is calculated using training data only. Validation results are used to select the model and its inputs, while the test period is reserved for the final evaluation.

### Overall test results

| Model | MAE (kW) | RMSE (kW) | R² | Precision | Recall | F1 |
|:--|--:|--:|--:|--:|--:|--:|
| Persistence | 0.412 | 0.624 | 0.390 | 0.427 | 0.428 | 0.428 |
| Gradient boosting | **0.356** | **0.507** | **0.596** | **0.566** | 0.383 | **0.457** |

The gradient boosting model reduced average prediction error (MAE) by approximately 14% compared with persistence. Its high demand warnings were more often correct, but it missed a larger share of actual high demand hours.

### Seasonal performance

![Seasonal forecasting and warning performance](docs/figures/seasonal_performance.png)

Winter had the strongest model warning performance, detecting 145 of 286 high demand hours. On the other hand, Summer detection was poor. Only 1 of 23 high demand hours were detected, despite summer having the lowest model MAE.

### Failure analysis and interpretation
![Example of a missed peak](docs/figures/missed_peak_example.png)

The largest underprediction among missed peaks occurred on February 21, 2010, at 11:00 AM. Actual demand was approximately 5.091 kW, while the model predicted 1.381 kW.

![Permutation importance on validation data](docs/figures/permutation_importance.png)

Permutation importance identified previous hour demand as the most influential individual input, followed by time of day features. This describes model reliance, not causal effects.

### Limitations

- Results describe one household and do not establish general performance across households.
- Examples with missing targets or required inputs are excluded. All feature comparisons use the same eligible examples.
- The final model does not use weather or appliance submeter readings.
- The test period ends on November 26, so the final month is incomplete.
- Seasonal comparisons do not establish why consumption changes.
- Better average prediction accuracy does not necessarily mean reliable high demand warnings.

Detailed experiment tables are available in `docs/results/`.

## Individual Contributions

This is an individual project by Minerva Tames Mejia. Model implementations are provided by scikit learn.


