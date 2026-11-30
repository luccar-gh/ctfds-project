# Sentence-BERT embeddings and automatic topic labels

This folder holds the NLP part: the new technique that was not taught in the course (Sentence-BERT embeddings and topic labelling).

## Method in brief

1. **Sentence-BERT** (Model: `FremyCompany/BioLORD-2023`) turns each of the 36,365 reviews of the four conditions into 768 numbers (C2).
2. **c-TF-IDF** (written from scratch) joins the reviews of each of 100 k-means clusters into one document and keeps its 30 most distinctive terms (words or two-word phrases) as candidates (C4).
3. **NPMI** evaluates the top 10 of those 30 against random terms (see Metrics below) (C7).
4. A **KeyBERT-style** step chooses 5 of the 30: close to the cluster centre, far from the condition centre, and different from each other (MMR, diversity 0.5) (C5).
5. **Drug check:** k-means on the embeddings (same k as before), with and without drug names, compared with TF-IDF clusters (C9).

## Contents

| Path | What it is |
|---|---|
| `nlp-embeddings.ipynb` | The whole analysis, step by step, documented, with its outputs |
| `outputs/` | Result files of the run in the notebook |
| `data/` | Files of the data-cleaning part (not committed; copy here or add on Kaggle). Files of the clustering part are read from `../clustering/outputs` |

| File in `outputs/` | Contents |
|---|---|
| `cluster_labels_final.csv` | One row per TF-IDF cluster: keywords, label, mean rating, top drugs, NPMI, cohesion |
| `cluster_topics_ctfidf.csv` | 	c-TF-IDF terms per cluster and overlap with the TF-IDF terms |
| `cluster_labels_sbert_auto.csv` | Five Sentence-BERT keywords per cluster |
| `cluster_coherence_metrics.csv` | NPMI, random baseline and cohesion per cluster |
| `sbert_vs_tfidf_summary.csv`, `sbert_masked_v2_summary.csv` | Clustering in meaning space, with and without drug names |
| `role_c_run_stats.json` | All numbers of the run |

## Notebook sections

| Section | What it does |
|---|---|
| C1 | Load the cleaned data and the TF-IDF clusters, keep the four conditions; C1b reloads the precomputed embeddings |
| C2–C3 | Sentence-BERT embeddings per condition; sanity check (rows, IDs, NaN, norm) |
| C4 | c-TF-IDF from scratch: the most distinctive terms of every cluster |
| C5 | KeyBERT-style keywords: similarity to the cluster centroid minus the condition centroid, with diversity (MMR) |
| C6–C7 | Cluster table; automatic metrics |
| C8 | Why only the k-means clusters are described (not DBSCAN) |
| C9 | k-means on the embeddings vs the TF-IDF clusters, with and without drug names |
| C10 | 	Deliverables for the LSH search and the validation part, run statistics |

## Metrics

| Metric | What it measures | Reference |
|---|---|---|
| NPMI (-1 to 1) | Top 10 c-TF-IDF terms of a cluster: mean over their 45 pairs of how much more often two terms appear in the same reviews than by chance (a pair that never appears together counts as -1) | Mean NPMI of 10 random terms of the same condition, taken from its candidates (union of the top 30 of its clusters); 200 draws per condition, seed 0 |
| Drug purity | Mean over clusters of the share of reviews that belong to the cluster's most frequent drug | **Chance level** (called `baseline_top_drug_share` in the notebook): share of the most frequent drug in the whole condition, i.e. the purity expected if the clusters ignored the drug |
| Cohesion gap | Similarity of a review to its own cluster centre minus to the nearest other centre, averaged (meaning space) | 0 = the cluster overlaps its neighbours |
| ARI | Agreement between two clusterings | 0 = as expected by chance, 1 = identical |

## Large files (Kaggle dataset)

The embeddings are too large for GitHub (`embeddings_all.npy` is about 395 MB), so they are in a public Kaggle dataset:

**<https://www.kaggle.com/datasets/claudiagranado/dataset-input-versionantiguaresultados>**

It contains `embeddings_all.npy` + `embeddings_all_ids.parquet` (one 768-number vector for each of the 128,663 reviews, computed with `FremyCompany/BioLORD-2023`) and the masked version `embeddings_masked_v2_all.npy` + `embeddings_masked_v2_all_ids.parquet` (the 36,365 reviews of the four conditions, with drug names masked). They were computed once in an earlier Kaggle session with the code of section C2; the notebook reloads them from this dataset (C1b), so they are not computed again. The `embeddings_all.npy` that the notebook writes covers only the 36,365 reviews of the four conditions.

## How to run

1. Put Role A's files (`reviews_clean_deduplicated.parquet`, `drug_families.csv`, `brand_generic_drug_name_pairs.csv`) and Role B's files (`cluster_assignments.parquet`, `cluster_profiles.csv`) in `data/`, or add them as Kaggle datasets.
2. **Kaggle (recommended):** add those datasets and the embeddings dataset above as inputs, turn Internet on (the model is downloaded from Hugging Face) and run **Save & Run All**. It takes about 20 minutes on a CPU; no GPU is needed because the embeddings are reloaded. Seeds are fixed (`random_state=0`).
3. **To compute the embeddings from scratch:** run without the embeddings dataset and delete cell C1b (it needs the dataset). Sections C2 and C9 then encode the reviews, which takes hours on a CPU, so use a GPU. `EMBED_ALL_OTHER_REVIEWS = True` also embeds the other 92k reviews.
4. Kaggle deletes `/kaggle/working` when the session ends, so download the outputs before closing.

Requires: `numpy`, `pandas`, `scipy`, `scikit-learn`, `sentence-transformers`. All parameters are in section 0 of the notebook.

### Using the outputs in another notebook

```python
from pathlib import Path
import numpy as np
import pandas as pd

folder = next(p for p in [Path('/kaggle/input'), Path('../nlp-embeddings/outputs')] if p.exists())
E   = np.load(next(folder.rglob('embeddings_all.npy')))                    # (n_reviews, 768), length 1
ids = pd.read_parquet(next(folder.rglob('embeddings_all_ids.parquet')))    # same row = same review_id
vec = dict(zip(ids['review_id'], E))                                        # vec[review_id] -> 768 numbers
labels = pd.read_csv(next(folder.rglob('cluster_labels_final.csv')))        # one row per cluster of B
```

## Main results (100 clusters of B, 300 LSA dimensions)

- **Topic terms:** c-TF-IDF overlaps 0.48 with B's top-10 terms. In 51 of 100 clusters a drug or condition name is among the first five terms (14.5% of the top-10 terms on average).
- **Coherence:** mean NPMI of the cluster terms is 0.128 against -0.178 for random term sets. The mean cohesion gap is about 0 (-0.008): B's clusters are mostly not separated in meaning space.
- **Drug purity:** unmasked, Sentence-BERT clusters are more drug-pure than B's in all four conditions (for example Depression 0.48 against 0.17, chance level 0.09). After masking drug names they fall to 0.14-0.31, below B's in all four, but still above the chance level.
- **Agreement with B:** the ARI is between 0.03 and 0.13 (0.02-0.07 with drug names masked), so the two clusterings are different.
- **DBSCAN:** 97-99.9% noise in Birth Control and Acne; in Depression and Pain one giant cluster plus micro-clusters and 27-31% noise.

## Limitations

- The keywords can only be terms that already appear in the c-TF-IDF candidates; they are suggestions, not final labels, and generic words, condition names and drug names slip in. This is measured, not filtered by hand.
- There is no manual labelling: the evaluation uses automatic metrics and a qualitative inspection of the keywords. The NPMI and cohesion evaluate the c-TF-IDF terms and B's clusters, not the Sentence-BERT keywords.
- One model only (BioLORD-2023, no model comparison); it reads at most 128 tokens, so longer reviews are truncated.
- The drug-name masking list is built only from project files and may miss some names. The share of names left after masking uses the same list, so it is not evidence that masking is complete.
- Number of candidates (30) and diversity (0.5) are design choices, not tuned on data.
