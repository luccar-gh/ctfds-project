# Data cleaning and LSH

This notebook prepares the dataset that the rest of the project works with, and uses LSH (locality-sensitive hashing, the course topic *finding similar items*) to find similar reviews.

## Data

215,063 patient reviews of medicines from **Drugs.com** (UCI Drug Review Dataset, Drugs.com version; Kaggle mirror `jessicali9530/kuc-hackathon-winter-2018`). Each review has a drug, a condition, a rating from 1 to 10 and the review text.

## What the notebook does

1. **Cleans the text**: fixes broken symbols and repairs disease names that were cut off (for example "Bipolar Disorde" becomes "Bipolar Disorder").
2. **Removes exact copies**: the same review often appears twice, once under the brand name of a drug (*Zoloft*) and once under its generic name (*Sertraline*). 86,311 copies are removed.
3. **Removes near-copies with MinHash + LSH**: reviews that are almost identical. Our own implementation, which finds similar texts without comparing all 8.3 billion pairs. 87 near-copies are removed.
4. **Checks that LSH works**: compares LSH with a brute-force comparison of 305 million pairs and with 5,000 test pairs of known similarity. LSH finds all 165 real near-copies and is about 39 times faster than comparing every pair (final run; the ratio varies between Kaggle runs because brute force is timed on a sample).
5. **Finds similar stories across drugs**: patients who describe the same experience with different medicines, found with LSH on the meaningful words of each review. The result is 1,711 shared stories and 93 drug pairs. A statistical test (permutation test) shows that 5 of these pairs share more stories than their condition alone explains.
6. **Gives every drug one canonical name**: `drug_canonical_name` in `drug_families.csv` is the generic name from the ATC mapping (families that mix two medicines are split). It is only added as a column; section 6 still counts drug families unless `USE_CANONICAL_DRUGS_IN_STORY_SEARCH = True`.
7. **Finds similar stories by meaning**: the same search on the Sentence-BERT embeddings of the NLP notebook (drug names masked), with our own LSH for cosine similarity (random hyperplanes), the same filters and the same test. It uses the 34,090 reviews of the four scope conditions that the word search also covers (the word search skips reviews with fewer than 20 words or 8 meaningful words, so 2,275 of the 36,365 embedded reviews are left out). On them it finds 13,679 shared stories and 8 significant drug pairs; the two versions share only 7 stories, so they capture different kinds of similarity.

**Main result:** 128,663 clean reviews with no copies, saved as `reviews_clean_deduplicated.parquet`.

## Where the results are

The small output files (tables, figures and `cleaning_run_stats.json`) of the final run are in `outputs/` of this folder. The `.parquet` files (the clean data and `similar_story_pairs.parquet`) are only in the **Output** tab of the Kaggle notebook:
https://www.kaggle.com/code/diegofogued/clean-and-deduplicate

| File | Contents |
|---|---|
| `reviews_clean_deduplicated.parquet` | The clean data |
| `drug_family_story_similarity.csv` | Drug pairs with similar stories and the test result (`is_significant`) |
| `drug_families.csv`, `brand_generic_drug_name_pairs.csv` | Brand and generic names of the same medicine |
| `cleaning_run_stats.json`, `lsh_setting_comparison.csv`, `lsh_recall_vs_theory.png` | All numbers of the run and the LSH figure |
| `drug_family_story_similarity_semantic.csv`, `semantic_vs_word_story_pairs.csv`, `semantic_lsh_s_curve.png` | The search by meaning and its comparison with the word version |

Inputs of the notebook: the Kaggle dataset above, plus (optional) the Sentence-BERT embeddings (Kaggle dataset `claudiagranado/dataset-input-versionantiguaresultados`) and `atc-mapping/outputs/drug_atc_mapping.csv`. Without them, the search by meaning is skipped and the canonical name falls back to the family name.

## Using the clean data in another Kaggle notebook

1. In the right-hand panel, click **Add Input > Notebook Output** and search for **"Clean and deduplicate"**.
2. Load the file with this code:

```python
from pathlib import Path
import pandas as pd

path = next(Path('/kaggle/input').rglob('reviews_clean_deduplicated.parquet'))
reviews = pd.read_parquet(path)
```

3. For the review text, use the column `review_text_clean`. It keeps punctuation and negations such as "no weight gain".

## How to run

**On Kaggle:** add the UCI dataset (and, optionally, the embeddings dataset and `atc-mapping/outputs/drug_atc_mapping.csv`) as inputs and run **Save & Run All**.

**Locally:** put `drugsComTrain_raw.tsv` and `drugsComTest_raw.tsv` in `data/raw/` (of this folder or of the repository), install `../requirements.txt` and run **Restart & Run All** (about 2 minutes). Without the embeddings, section 6b is skipped.

## Reproducibility check (25 Nov)

A local rerun from the raw UCI files (the `.tsv` version, in `data/raw/` of this folder or of the repository) gives the same 128,663 clean reviews and exactly the section 6 numbers above (1,711 shared stories, 93 drug pairs, 5 significant) in about 2 minutes. **`nltk` is required**: without it the similar-story search used to skip stemming silently and find other stories (667 instead of 1,711), so the notebook now stops with an error instead.

The saved notebook is the final Kaggle run (26 Nov) with all three inputs, so every step has its outputs, including **section 6.1b** (3,617 of 3,669 names get the generic name of the ATC mapping; 9 mixed families split) and **section 6b** (the step 7 numbers above). After importing a notebook into Kaggle, check the input panel: the import resets the inputs to those saved in the file.
