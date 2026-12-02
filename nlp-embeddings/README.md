# Sentence-BERT embeddings and automatic topic labels

This folder holds the new technique that was not taught in the course. The method, the metrics, the results and the limitations are explained step by step in the notebook; this file only says what is here and how to run it.

## Contents

| Path | What it is |
|---|---|
| `nlp-embeddings.ipynb` | The whole analysis, documented, with its outputs |
| `outputs/` | Result files of the run in the notebook |
| `data/` | Input files (not committed; see How to run). The clustering results are read from `../clustering/outputs` |

| File in `outputs/` | Contents |
|---|---|
| `cluster_labels_final.csv` | One row per TF-IDF cluster: keywords, label, mean rating, top drugs, NPMI, cohesion |
| `cluster_topics_ctfidf.csv` | c-TF-IDF terms per cluster and overlap with the TF-IDF terms |
| `cluster_labels_sbert_auto.csv` | Five Sentence-BERT keywords per cluster |
| `cluster_coherence_metrics.csv` | NPMI, random baseline and cohesion per cluster |
| `sbert_vs_tfidf_summary.csv`, `sbert_masked_v2_summary.csv` | Clustering in meaning space, with and without drug names |
| `role_c_run_stats.json` | All numbers of the run |

## Large files (Kaggle dataset)

The embeddings are too large for GitHub, so they are in a public Kaggle dataset:

**<https://www.kaggle.com/datasets/claudiagranado/dataset-input-versionantiguaresultados>**

It contains `embeddings_all.npy` + `embeddings_all_ids.parquet` (one 768-number vector for each of the 128,663 reviews, computed with `FremyCompany/BioLORD-2023`) and the masked version `embeddings_masked_v2_all.npy` + `embeddings_masked_v2_all_ids.parquet` (the 36,365 reviews of the four conditions, with drug names masked). They were computed once in an earlier Kaggle session with the code of section C2; the notebook reloads them from this dataset (C1b), so they are not computed again. The `embeddings_all.npy` that the notebook writes covers only the 36,365 reviews of the four conditions.

## How to run

**Kaggle (recommended):** open the notebook (https://www.kaggle.com/code/claudiagranado/nlp-embeddings). The inputs are already attached (cleaned data, clustering results and the embeddings dataset above). Turn Internet on (the model is downloaded from Hugging Face) and run **Save & Run All**. It takes about 20 minutes on a CPU; no GPU is needed because the embeddings are reloaded. Seeds are fixed (`random_state=0`).

**Elsewhere:** put the files from `data-cleaning-and-lsh/` (`reviews_clean_deduplicated.parquet`, `drug_families.csv`, `brand_generic_drug_name_pairs.csv`) and `clustering/` (`cluster_assignments.parquet`, `cluster_profiles.csv`) in `data/`, and the embeddings from the dataset above next to the notebook. Requires `numpy`, `pandas`, `scipy`, `scikit-learn` and `sentence-transformers`. All parameters are in section 0 of the notebook.

**To compute the embeddings from scratch:** run without the embeddings dataset and delete cell C1b (it needs the dataset). Sections C2 and C9 then encode the reviews, which takes hours on a CPU, so use a GPU. `EMBED_ALL_OTHER_REVIEWS = True` also embeds the other 92k reviews.

### Using the outputs in another notebook

```python
from pathlib import Path
import numpy as np
import pandas as pd

folder = next(p for p in [Path('/kaggle/input'), Path('../nlp-embeddings/outputs')] if p.exists())
E   = np.load(next(folder.rglob('embeddings_all.npy')))                    # (n_reviews, 768), length 1
ids = pd.read_parquet(next(folder.rglob('embeddings_all_ids.parquet')))    # same row = same review_id
vec = dict(zip(ids['review_id'], E))                                        # vec[review_id] -> 768 numbers
labels = pd.read_csv(next(folder.rglob('cluster_labels_final.csv')))        # one row per TF-IDF cluster
```
