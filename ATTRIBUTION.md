# Attribution

## Dataset

Hebrail, G., & Berard, A. (2006).
Individual Household Electric Power Consumption [Dataset].
UCI Machine Learning Repository.
https://doi.org/10.24432/C58K54

License: Creative Commons Attribution 4.0 International.

I downloaded the original measurements and prepared the hourly
dataset and forecasting features used in this project.

## Research Paper Reference
Gasparin, A., Lukovic, S., & Alippi, C. (2019).
Deep Learning for Time Series Forecasting: The Electric Load Case.
https://arxiv.org/abs/1907.09207

## Software

- pandas: data loading and preparation.
- NumPy: numerical calculations.
- scikit-learn: model implementations, preprocessing,
  evaluation metrics, and permutation importance.
- Matplotlib: visualizations.
- joblib: model serialization.

## AI development tools

I used OpenAI's ChatGPT for code generation,
development guidance, and help drafting project materials.

In `notebooks/electricity_forecasting.ipynb`, ChatGPT generated code
for these sections:
- Downloading and inspecting the dataset.
- Preparing hourly electricity measurements.
- Training a linear forecasting model.
- Training a nonlinear forecasting model.

For the remaining notebook sections, I used ChatGPT for hints and
guidance on how to develop the implementation.

ChatGPT also helped establish the repository directory structure
and generate initial README and attribution templates based on the
project requirements. It helped draft the video scripts, which I
edited before recording the videos myself. It also assisted with
revising code comments and written explanations.

My contributions included developing the remaining sections with
AI guidance, editing project materials, recording the videos, and
introducing a human-behavior perspective when discussing household
electricity demand and the limitations of the available inputs.

## Author Contributions

This is an individual project by Minerva Tames Mejia, developed
with the ChatGPT assistance described above. The underlying
machine learning algorithms are provided by scikit-learn.

The underlying learning algorithms are implemented by
scikit-learn, rather than written from scratch.
