# SDG3 World Happiness Regression Analysis

A machine learning project predicting national happiness scores using the World Happiness Report dataset (2015–2019), developed as part of an SDG 3: Good Health and Well-Being initiative.

---

## Project Structure

```
SDG3-Happiness-Regression/
├── sdg3_happiness_regression_midterm.py   # Main script
├── 2015.csv                               # World Happiness Report data
├── 2016.csv
├── 2017.csv
├── 2018.csv
├── 2019.csv
├── requirements.txt                       # Python dependencies
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/jassin-chou/SDG3-Happiness-Regression.git
cd SDG3-Happiness-Regression
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**Mac / Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the program

```bash
python sdg3_happiness_regression_midterm.py
```

The program will process the data, train the model, print evaluation metrics to the terminal, and save five visualization charts as PNG files in the project folder.

---

## Model Performance

| Metric | Score |
|--------|-------|
| R² (Test Set) | 0.7617 |
| RMSE | 0.5606 |
| MAE | 0.4289 |
| 5-Fold CV R² | 0.7774 ± 0.0474 |

## Feature Importance

| Rank | Feature | Importance |
|------|---------|------------|
| 1 | GDP per Capita | 44.7% |
| 2 | Health (Life Expectancy) | 30.4% |
| 3 | Freedom | 10.0% |
| 4 | Social Support | 6.2% |
| 5 | Generosity | 4.5% |
| 6 | Perceptions of Corruption | 4.2% |

---

## Visualizations

The following charts are automatically generated when the program is run:

- `scatter_correlations.png` — Pearson correlation between each feature and happiness score
- `correlation_heatmap.png` — Pairwise feature correlation matrix
- `score_distribution.png` — Annual happiness score distribution (2015–2019)
- `model_evaluation.png` — Actual vs. predicted scores and residual distribution
- `feature_importance.png` — Random Forest feature importance ranking

---

## Dataset

**Source:** [World Happiness Report — Kaggle](https://www.kaggle.com/datasets/unsdsn/world-happiness)

Published annually by the Sustainable Development Solutions Network (SDSN), based on data from the Gallup World Poll.

| Year | Countries | Rows |
|------|-----------|------|
| 2015 | 158 | 158 |
| 2016 | 157 | 157 |
| 2017 | 155 | 155 |
| 2018 | 156 | 156 |
| 2019 | 156 | 156 |

**Notes:**
- Raw data: 782 records across five years; 627 retained after cleaning
- Column names were harmonized across years using a unified mapping schema
- Missing values imputed with column medians
- All features normalized using MinMaxScaler prior to training

---

## Requirements

- Python 3.8+
- pandas, numpy, scikit-learn, matplotlib, seaborn

Install all dependencies with:
```bash
pip install -r requirements.txt
```
