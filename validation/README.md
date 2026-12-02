# Validation against ATC classes and rating prediction

This notebook is the last stage of the pipeline. It answers the last two research questions:

- **RQ3**: *Which drugs do patients experience similarly, regardless of official classification?* Every drug gets an **experience profile**, drugs are compared by profile, and the result is checked against the **ATC classes** of the ATC mapping.
- **RQ4**: *Does the type of experience a patient reports predict their rating?* The clustering notebook showed that the mean rating differs between the k-means clusters; here a model predicts a high or low rating from the cluster, against a baseline and against "only knowing the drug".

## Data

The outputs of the other notebooks, joined on `review_id` (36,360 reviews of Birth Control, Depression, Pain and Acne):

| File | From | Locally | On Kaggle |
|---|---|---|---|
| `cluster_assignments.parquet` | clustering | `../clustering/outputs` (in the repo) | output of the clustering notebook |
| `scope_review_atc.csv`, `atc_class_names.csv` | ATC mapping | `../atc-mapping/outputs` (in the repo) | output of the ATC-mapping notebook |
| `baskets.parquet` | frequent itemsets | `../frequent_itemsets/outputs` (in the repo) | output of the frequent-itemsets notebook |
| `cluster_labels_final.csv` (optional) | NLP | `../nlp-embeddings/outputs` (in the repo) | output of the NLP notebook |
| `embeddings_masked_v2_all.npy` + `_ids.parquet` (optional) | NLP | not in the repo (395 MB) | Kaggle dataset of the embeddings |

Without the embeddings the notebook runs everything except the optional *meaning* view. The topic labels are attached to the clusters only if they were made on the same clustering (same cluster sizes); otherwise the notebook says so and leaves them out.

## What the notebook does

1. **Load and join** the clusters, the ATC classes and the side-effect baskets.
2. **One identity per drug**: the active ingredient (`generic_name` from the ATC mapping), so *Zoloft* and *Sertraline* are one drug, and drug families that mix two medicines (*Gabapentin* + Tramadol, *Duloxetine* + Pregabalin) are split. An ingredient with two classes in a condition gets the class in its name (*diclofenac (M02AA)* gel vs *diclofenac (M01AB)* tablet). Drugs with at least 50 reviews in the condition are compared: 15 in Birth Control, 24 in Depression, 27 in Pain, 15 in Acne (91-100 % of the reviews).
3. **Experience profiles**:
   - **side effects**: % of the drug's reviews that report each side effect (from the baskets);
   - **experience types**: % of the drug's reviews in each k-means cluster, without the clusters where one drug has ≥ 50 % of the reviews (those clusters are a drug name, not an experience: 26 of the 100 clusters);
   - two robustness checks of the side-effect profiles: **z-scored** (rare side effects weigh as much as common ones) and **composition** (which side effects, not how many);
   - optional **meaning**: the mean of the masked Sentence-BERT embeddings of the drug's reviews.
4. **Similarity between drugs**: *centred cosine* (the condition's mean profile is subtracted first, so two drugs are similar when they differ from the average drug in the same direction), and a map of the drugs by hierarchical clustering (average linkage), shown as heatmaps.
5. **Agreement with ATC**, with a null model of 10,000 random shuffles of the classes among the drugs:
   - **same-class gap**: mean similarity of same-class pairs minus different-class pairs (main test, Benjamini-Hochberg over all tests);
   - **nearest neighbour**: is each drug's most similar drug in the same class?
   - **ARI** between the drug tree and the classes.
6. **Exceptions**: drugs of different classes that patients describe alike, and drugs of one class that they describe differently, with the side effects that explain each pair (drugs with ≥ 100 reviews).
7. **Rating prediction**: high (≥ 7) vs low (≤ 4) rating, logistic regression, 5-fold cross-validation, ROC AUC and balanced accuracy, for the drug alone, the experience type, the side effects and their combinations.
8. **Save** the tables, figures and `validation_run_stats.json`, and print the summary for the report.

## Main results

**RQ3: drugs of the same ATC class do feel alike, in all four conditions.** Side-effect profiles, ATC level 4:

| Condition | Drugs | Same-class gap | q | Nearest drug in same class (chance) |
|---|---|---|---|---|
| Birth Control | 15 | +0.60 | < 0.001 | 93 % (41 %) |
| Depression | 24 | +0.14 | 0.006 | 53 % (29 %) |
| Pain | 27 | +0.33 | 0.001 | 44 % (7 %) |
| Acne | 15 | +0.92 | < 0.001 | 55 % (14 %) |

The result holds with the experience types, with z-scored and composition profiles, and at ATC level 3: all 32 tests have q ≤ 0.05. The weakest is Birth Control with experience types at level 4 (gap +0.13, q = 0.05), because ten of its 23 clusters are a drug name and are left out of that view. The drug map recovers the classes best in Birth Control (ARI 0.81): IUDs, combined pills and progestogen-only methods form separate blocks. Depression has the weakest gap, because ATC's *N06AX Other antidepressants* mixes very different drugs. Inside N06AX the patients separate the SNRIs (venlafaxine, desvenlafaxine, duloxetine) from mirtazapine.

**Exceptions** (different class, experienced alike):

- *mirtazapine* (N06AX) and *quetiapine* (N05AH), similarity 0.87: weight gain and drowsiness, both sedating antihistaminic drugs.
- *venlafaxine* (SNRI) and *paroxetine* (SSRI): withdrawal and dizziness, both known for discontinuation symptoms.
- *NuvaRing* (G02BB, vaginal ring) and *Xulane* (G03AA, patch): fewer cramps, less acne and spotting than the pills. Both are non-oral combined methods.
- *methadone* (N07BC, used for opioid dependence) and *oxycodone* (N02AA): patients describe methadone as an opioid painkiller.

**RQ4: the type of experience predicts the rating, beyond the drug.** ROC AUC, high vs low rating:

| Features | Birth Control | Depression | Pain | Acne |
|---|---|---|---|---|
| drug only | 0.58 | 0.62 | 0.71 | 0.66 |
| experience type | 0.71 | 0.67 | 0.71 | 0.68 |
| side effects | 0.76 | 0.67 | 0.61 | 0.66 |
| drug + experience type | 0.71 | 0.71 | 0.76 | 0.71 |
| all three | 0.81 | 0.75 | 0.79 | 0.74 |

The experience type says more about the rating than the drug in Birth Control, Depression and Acne, and as much in Pain (0.709 vs 0.705). Adding it to the drug helps in all four conditions. Ratings are polarised: 35-44 % of the reviews are a 1 or a 10, and only 6-13 % are a 5 or 6.

These numbers use the committed k-means clusters (300 LSA components). The side-effect results do not depend on the clustering.

## Where the results are

| File | Contents |
|---|---|
| `outputs/atc_agreement.csv` | Every test (condition × view × ATC level) |
| `outputs/profile_exceptions.csv` | The exceptions and the side effects behind them |
| `outputs/rating_prediction.csv` | AUC and balanced accuracy per condition and feature set |
| `outputs/drug_table.csv` | The drugs, their class, number of reviews and mean rating |
| `outputs/drug_profiles_side_effects.csv`, `drug_profiles_experience_types.csv` | The profiles |
| `outputs/drug_pair_similarity.csv` | Every pair of drugs, per view, with `same_class_level_4/3` |
| `outputs/cluster_rating_table.csv` | Mean rating per k-means cluster, with its topic label |
| `outputs/figures/` | `drug_similarity_side_effects`, `drug_similarity_experience_types`, `atc_permutation_test`, `rating_prediction_auc` |
| `outputs/validation_run_stats.json` | All numbers of the run |

## How to run

Locally: **Restart & Run All** (about 1-2 minutes); every input it needs is in the repo. On Kaggle: add the outputs of the clustering, ATC-mapping and frequent-itemsets notebooks as inputs (and the embeddings dataset for the meaning view). All parameters are in section *0. Setup and parameters*. Requires `numpy`, `pandas`, `pyarrow`, `scipy`, `scikit-learn` and `matplotlib`.

## Limitations

- ATC level 4 is a coarse yardstick for Depression (*N06AX*), and many Pain classes have a single drug.
- The profiles inherit the extractor's errors (precision 0.74, recall 0.67) and the drug-name effect of the k-means clusters.
- In Pain, *headache* is often the pain being treated, not a side effect.
- Some clusters are opinions (*saved my life*), which helps the rating prediction.
- Reviews over-represent strong experiences. A profile describes what reviewers report, not true side-effect rates.
