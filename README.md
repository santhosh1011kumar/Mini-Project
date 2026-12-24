# AI-Driven Geospatial Analysis for Air Pollution Monitoring and Prediction (Chennai)

Next-day **PM2.5** forecasting for **Chennai, India**, using open OpenAQ data. The project compares five deep learning models, five Transformer variants and two baselines (persistence and linear regression) with MAE, MSE and RMSE.

> Mini Project, B.Tech Artificial Intelligence and Data Science, Saveetha Engineering College, Thandalam, Chennai (Anna University).
---
## Guider

 Mentor :  Dr. Umarani V, M.E., Ph.D.,
            Associate Professor, CSE 

---
---

## Team

| Role | Name | Reg. No. |
|---|---|---|
| Student | Santhosh Kumar A | 212224230250 |
| Student | Venkatesan R | 212224230299 |
| Student | Mohammad Ashfaq Nadeem A | 212224230166 |
 

---

## Table of contents
1. [Overview](#overview)
2. [Features](#features)
3. [Dataset](#dataset)
4. [Methodology](#methodology)
5. [Models](#models)
6. [Results](#results)
7. [Project structure](#project-structure)
8. [Getting started](#getting-started)
9. [Usage](#usage)
10. [Limitations](#limitations)
11. [Future work](#future-work)
12. [References](#references)
13. [License and contact](#license-and-contact)

---

## Overview
Fine particulate matter (PM2.5) harms health, and cities need a forecast one day ahead so that people and authorities can act. This project predicts tomorrow's city-level PM2.5 in Chennai from the last 14 days of pollutant readings and compares how well different models do it.

**Main finding:** a simple linear regression model (99 parameters) matches the best deep model (Transformer-Deep) on the test set, and both cut the persistence error by about 28%.

## Features
- Daily city-level series built from all Chennai stations
- 10 neural models (5 deep learning + 5 Transformer variants) under identical training
- Persistence and linear regression baselines
- Chronological 70/15/15 split with no data leakage
- MAE, MSE and RMSE in µg/m³
- Graphs: yearly PM2.5 pattern, metric comparison, validation loss, forecast against actual, scatter plot
- Optional maps of Tamil Nadu and gridded satellite maps of Chennai (Google Earth Engine)

## Dataset
- **Source:** [OpenAQ](https://openaq.org), Chennai measurements, January 2020 to October 2026
- **File:** `openaq_measurements.csv`
- **Pollutants:** PM2.5, PM10, NO₂, SO₂, CO
- **Pre-processing:**
  - broken rows and negative values removed
  - all stations averaged into one daily series
  - gaps of up to 3 days interpolated
  - values clipped at the 99.9th percentile of the training data
  - min-max scaling fitted on the training data only
- **Features per day (7):** the 5 pollutants plus sin and cos of the day of the year
- **Target:** next-day PM2.5 from a 14-day window

## Methodology
```
OpenAQ CSV -> clean and daily average -> features and 14-day windows
   -> chronological split (70/15/15) -> scale (train only)
   -> train models -> evaluate on test set (MAE, MSE, RMSE) -> graphs
```
Training: Adam (learning rate 0.001), MSE loss, batch size 32, up to 40 epochs, early stopping (patience 8), learning-rate reduction (patience 4), seed 42.

## Models
| Family | Models |
|---|---|
| Baselines | Persistence, Linear Regression |
| Deep learning | MLP, CNN, LSTM, GRU, CNN-LSTM |
| Transformer | Standard, Deep, Wide, MultiBlock, Conv |

## Results
Test-set RMSE (µg/m³). Full MAE, MSE and RMSE are in `results/results_table.csv`.

| Model | RMSE |
|---|---|
| **Transformer-Deep** | **4.24** |
| Linear Regression | 4.26 |
| CNN | 4.38 |
| GRU | 4.38 |
| LSTM | 4.48 |
| Transformer-Conv | 4.50 |
| Transformer-Wide | 4.54 |
| Transformer-Standard | 4.76 |
| CNN-LSTM | 4.79 |
| Transformer-MultiBlock | 4.82 |
| Persistence | 5.92 |
| MLP | 6.90 |

## Project structure
> Adjust this to match your repository.
```
.
├── README.md
├── requirements.txt
├── data/
│   └── openaq_measurements.csv
├── notebooks/
│   └── pm25_chennai_analysis.ipynb      # Colab notebook
├── src/
│   ├── preprocess.py
│   ├── models.py
│   └── train_evaluate.py
├── maps/
│   ├── tamilnadu_maps.py                # Tamil Nadu pollutant maps
│   └── gee_gridded_maps.py              # Earth Engine satellite maps
├── results/
│   ├── results_table.csv
│   └── figures/
├── report/
│   └── Chennai_PM25_IEEE_Report.docx
└── docs/
```

## Getting started

### Requirements
- Python 3.10 or later
- A normal laptop or Google Colab (no special GPU needed)

### Install
```bash
git clone <YOUR-REPOSITORY-URL>
cd <YOUR-REPOSITORY-NAME>
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Suggested `requirements.txt`:
```
numpy
pandas
scikit-learn
tensorflow
matplotlib
```
For the satellite maps also add: `earthengine-api geemap contextily`.

## Usage
1. Put `openaq_measurements.csv` in the `data/` folder.
2. Run the notebook `notebooks/pm25_chennai_analysis.ipynb` (Colab or Jupyter), or run the scripts in order.
3. Results (`results_table.csv`, figures, `results.zip`) are written to `results/`.
4. Optional maps:
   - `python maps/tamilnadu_maps.py` for Tamil Nadu maps of the last 6 and 12 months (needs a Tamil Nadu boundary GeoJSON).
   - `maps/gee_gridded_maps.py` for satellite maps (needs a free Google Earth Engine account and project id).

## Limitations
- City-level averages only, so differences inside Chennai are not analysed
- No weather inputs (temperature, humidity, wind)
- One-day forecast horizon, one training run per model
- Small training set (a few thousand windows at most)
- OpenAQ data have sensor gaps and calibration differences

## Future work
- Add weather data and station-level maps
- Test multi-day horizons and repeat runs with several seeds
- Add explainability (SHAP) and a deployed dashboard

## References
See the project report for the full list of references (2024 to 2026).

## License and contact
- License: `<MIT / Apache-2.0 / add your choice>`
- Contact: `<team email>`
- Report and demo video: `<GitHub link>` / `<YouTube link>`
