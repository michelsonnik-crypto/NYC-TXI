# NYC Uber wait time prediction

The project predicts the median wait in minutes for each pickup zone and hour. Wait time is measured from the ride request to pickup.

## Run in Google Colab

Use the same Google Drive account throughout. Create `MyDrive/NYC_wait_project/agg` if it does not exist, then run the notebooks in order. Allow Drive access when prompted.

| Notebook | Task | Run |
| --- | --- | --- |
| [01_explore_jan2024.ipynb](01_explore_jan2024.ipynb) | Download NYC TLC high-volume trip records and aggregate wait times by pickup zone and hour. | [Open in Colab](https://colab.research.google.com/github/michelsonnik-crypto/NYC-TXI/blob/main/01_explore_jan2024.ipynb) |
| [02_analysis.ipynb](02_analysis.ipynb) | Explore waiting times by day of week and hour. | [Open in Colab](https://colab.research.google.com/github/michelsonnik-crypto/NYC-TXI/blob/main/02_analysis.ipynb) |
| [03_features.ipynb](03_features.ipynb) | Build lagged features and chronological data splits. | [Open in Colab](https://colab.research.google.com/github/michelsonnik-crypto/NYC-TXI/blob/main/03_features.ipynb) |
| [04_models.ipynb](04_models.ipynb) | Compare historical baselines, linear regression and XGBoost. | [Open in Colab](https://colab.research.google.com/github/michelsonnik-crypto/NYC-TXI/blob/main/04_models.ipynb) |

Notebook 01 downloads monthly [NYC TLC trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) and writes `agg_all.parquet` under `MyDrive/NYC_wait_project`. Notebooks 02–04 read this file. Notebook 03 also writes `features.parquet` for notebook 04. The Parquet files are excluded from this repository.
