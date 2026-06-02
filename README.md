# Amazon Health and Personal Care Product Recommendation with PySpark ALS

## Overview

This repository contains a cleaned GitHub portfolio version of a coursework project for a Big Data in Machine Learning course. The project builds a product recommendation model using the Amazon Health and Personal Care review dataset and PySpark's Alternating Least Squares (ALS) implementation.

The goal is to demonstrate a reproducible Spark-based machine learning workflow: loading semi-structured data, preprocessing user-item ratings, training a recommender model, evaluating predictions, and generating product recommendations for selected users.

This is not presented as a research paper. It is a polished portfolio version of a coursework assignment, with transparent evaluation and limitations.

## Problem statement

Given Amazon product review data, use the following three fields:

- `reviewerID`: user identifier
- `asin`: Amazon product identifier
- `overall`: user rating score

Build a model that predicts ratings for products that users have not interacted with, then generate product recommendations for these users:

- `A15GHUAXG7RZ0B`
- `APWCLRB3H1AVJ`
- `AYHK6XW3DRSWR`

## Dataset

Dataset file expected by the notebook:

```text
data/reviews_Health_and_Personal_Care_5.json.gz
```

The raw file is not included in this repository because it is a large external dataset. See [`data/README.md`](data/README.md) for placement instructions.

Only three columns are used for modeling:

| Column | Meaning | Role |
|---|---|---|
| `reviewerID` | User ID | User identifier |
| `asin` | Product ID | Item identifier |
| `overall` | Rating score | Target variable |

## Methods / ML workflow

The notebook follows this workflow:

1. Environment setup for Google Colab or local execution.
2. Load the JSON.GZ dataset with Spark.
3. Select the required columns: `reviewerID`, `asin`, and `overall`.
4. Check missing values, rating range, user count, product count, and duplicate user-product pairs.
5. Convert string IDs to numeric indices using `StringIndexer`.
6. Split the data into train and test sets with a fixed random seed.
7. Train a PySpark ALS recommender model for explicit ratings.
8. Evaluate with RMSE and MAE.
9. Compare against a simple global-mean baseline.
10. Generate top-N product recommendations for the requested users.
11. Remove products already reviewed by each target user before presenting final recommendations.

## Key results from one local runtime run

The following values come from one successful run in this environment using a runtime-friendly ALS configuration:

| Metric | Value |
|---|---:|
| Reviews | 346355 |
| Unique users | 38609 |
| Unique products | 18534 |
| Duplicate user-product pairs | 0 |
| ALS RMSE | 1.2531 |
| ALS MAE | 0.9759 |
| Global mean baseline RMSE | 1.1154 |
| Global mean baseline MAE | 0.8840 |

In this run, the ALS model did not outperform the simple global-mean baseline. This suggests that the current ALS configuration is useful as a baseline recommender workflow, but further tuning and ranking-based evaluation would be needed before treating it as a strong production recommendation model.

## How to run

### Option 1: Google Colab

1. Open the notebook:

```text
notebooks/amazon_health_als_recommender_clean.ipynb
```

2. Run the environment setup cell at the top of the notebook.
3. Place the dataset at:

```text
content/data/reviews_Health_and_Personal_Care_5.json.gz
```

In Colab, this usually means creating a `data/` folder in the current runtime and uploading or copying the dataset there.

4. Run the notebook cells from top to bottom.

### Option 2: Local macOS / Linux

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Then open:

```text
notebooks/amazon_health_als_recommender_clean.ipynb
```

## Repository structure

```text
spark-recommender-health-personal-care/
├── README.md
├── requirements.txt
├── .gitignore
├── NOTEBOOK_REVIEW_NOTES.md
├── data/
│   └── README.md
└── notebooks/
    └── amazon_health_als_recommender_clean.ipynb
```

## Skills demonstrated

- PySpark DataFrame operations
- JSON.GZ data loading with Spark
- Data quality checks and preprocessing
- User-item recommendation modeling
- Collaborative filtering with ALS
- String indexing for user/item IDs
- Train/test evaluation with RMSE and MAE
- Baseline model comparison
- Reproducible notebook organization
- GitHub portfolio project structure

## Limitations

- The dataset includes only review interactions and does not include product metadata such as product name, category hierarchy, price, or description.
- Recommendations are shown as ASIN product IDs only.
- ALS predictions are not automatically constrained to the original 1–5 rating range, so predicted scores may exceed 5. In this project, predicted scores are used mainly for ranking.
- The train/test split is interaction-level, not user-level or time-based.
- The model was not extensively hyperparameter tuned.
- In the reported local run, ALS did not outperform the simple global-mean baseline.

## Possible future improvements

- Add product metadata to display readable product names.
- Tune ALS hyperparameters more systematically.
- Try time-based validation if timestamps are used.
- Compare ALS against item-based collaborative filtering or hybrid recommenders.
