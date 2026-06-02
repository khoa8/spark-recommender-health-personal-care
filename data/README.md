# Dataset placement

The raw dataset is not included in this repository.

Place the Amazon Health and Personal Care review file here:

```text
data/reviews_Health_and_Personal_Care_5.json.gz
```

The notebook expects this relative path by default.

## Why the dataset is not committed

The file is a large external dataset. To keep the GitHub repository lightweight and avoid redistributing data with unclear licensing terms, the raw data should be downloaded separately and placed in this folder before running the notebook.

## Required columns

The project uses only these fields:

- `reviewerID`
- `asin`
- `overall`
