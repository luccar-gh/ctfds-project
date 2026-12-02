# Clustering

This notebook vectorises every patient review in the four scope conditions and
clusters them with **k-means** and **DBSCAN**, choosing *k* by minimising the
**Davies-Bouldin index**.  It answers research question 1: *Can patient reviews
be grouped into common experience types?*

## Data

The output of the data-cleaning notebook: `reviews_clean_deduplicated.parquet`
(128,663 clean reviews) and `drug_families.csv`.  We use the 36,365 reviews of
the four conditions: **Birth Control, Depression, Pain and Acne**.

## What the notebook does

1. **Load and scope**: load the clean data, keep the four conditions.
2. **TF-IDF vectorisation**: one vectoriser per condition (20k features,
   unigrams to trigrams, `sublinear_tf=True`).
3. **Dimensionality reduction**: TruncatedSVD (300 components, LSA) + L2
   normalisation so Euclidean distance approximates cosine distance.
4. **K-means sweep**: sweep k = 2 … 26 per condition, plot Davies-Bouldin
   index and inertia elbow.  Result: k = 23 (Birth Control), 26 (Depression),
   26 (Pain), 25 (Acne).  Section 4.1 explains the choice: DB keeps falling up
   to k = 50, so k is chosen by the elbow and by interpretability.
5. **DBSCAN**: kNN distance plot to choose eps, then grid search over
   eps × min_samples; score valid configs with Davies-Bouldin.
6. **Compare**: side-by-side DB scores for k-means vs DBSCAN.
7. **Cluster profiles**: top-10 TF-IDF terms per cluster, mean rating,
   sample reviews, heatmap of term weights, 2D scatter plot.
8. **Rating vs cluster**: a Kruskal-Wallis test (does cluster membership
   predict rating?) and a boxplot per condition.
9. **Save outputs**: parquet, CSV and JSON for the report.

## What is in this folder

| Path | What it is |
|---|---|
| `clustering.ipynb` | The whole analysis, step by step |
| `data/` | Input files from the data-cleaning notebook (not committed; copy them here or add them on Kaggle) |
| `outputs/` | Created by the notebook |

## Where the results are

| File | Contents |
|---|---|
| `outputs/cluster_assignments.parquet` | Cluster of every review; join to any table on `review_id` |
| `outputs/cluster_profiles.csv` | Top terms and mean rating per cluster |
| `outputs/figures/` | Figures: `kmeans_sweep`, `dbscan_knn_distances`, `kmeans_scatter`, `cluster_terms_*`, `rating_by_cluster` |
| `outputs/clustering_run_stats.json` | All numbers of the run (k_best, DB scores, Kruskal-Wallis) |

## Using the cluster assignments in another notebook

```python
from pathlib import Path
import pandas as pd

folder = next(p for p in [Path('/kaggle/input'), Path('../clustering/outputs')] if p.exists())
clusters = pd.read_parquet(next(folder.rglob('cluster_assignments.parquet')))
```

Columns: `review_id`, `condition_name`, `drug_family`, `rating`,
`kmeans_cluster`, `dbscan_cluster`.  Join on `review_id`.

## How to run

Put the two files of the data-cleaning notebook in `data/` (or add its output
on Kaggle), then **Restart & Run All** (about 15 minutes on a laptop).  All
parameters are in section *0. Setup and parameters*.  Requires: `numpy`,
`pandas`, `scipy`, `scikit-learn`, `matplotlib` and `fastparquet` (the parquet
engine used in section 1).

