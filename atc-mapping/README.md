# ATC mapping

This notebook gives every drug in the reviews its **ATC class** (the WHO classification of medicines, for example *N06AB = SSRIs*), so the validation notebook can check whether drugs that patients experience alike also share a class.

## Data

The clean reviews from the data-cleaning notebook (`reviews_clean_deduplicated.parquet`), with 3,669 drug names. The ATC codes come from **RxNorm** (US National Library of Medicine, free RxNav API): it knows the US brand names of Drugs.com and links each one to its active ingredient and its WHO ATC codes.

## What the notebook does

1. **Looks up every drug name in RxNorm**: brand, then active ingredient, then ATC codes. Every answer is saved in `rxnav_cache.json.gz`, so the notebook runs again without internet.
2. **Fills the gaps**: a name RxNorm does not know takes the codes of the brand or generic name it shares reviews with. A short list checked by hand fixes IUDs (*Mirena*), emergency pills (*Plan B*) and diclofenac gel.
3. **Checks the result**: coverage, unmapped names and a random sample by hand.
4. **Gives one class per drug** for birth control, depression, pain and acne. Some drugs have several codes (clindamycin: acne gel, vaginal cream, antibiotic), so the class that fits the condition is chosen.
5. **Uses the most specific name of each review**: 1,220 Mirena and Kyleena reviews are kept as *Levonorgestrel* in the clean data, so they are classified by the brand in `drug_name_aliases`.

**Main result:** 99.8% of the reviews have an ATC class, and 100% of the reviews for birth control, depression, pain and acne.

## Where the results are

The output files are in the `outputs` folder. They were made from the clean data (`reviews_clean_deduplicated.parquet`, 128,663 reviews), so `scope_review_atc.csv` has exactly the 36,365 reviews used by the clustering, NLP and frequent-itemsets notebooks. The validation notebook that uses these classes is in [`../validation`](../validation).

| File | Contents |
|---|---|
| `scope_review_atc.csv` | One ATC class per review (birth control, depression, pain, acne) |
| `drug_condition_atc.csv` | One ATC class per drug and condition |
| `drug_atc_mapping.csv`, `drug_atc_codes.csv` | All ATC codes of every drug name |
| `atc_class_names.csv` | Names of the ATC classes |
| `atc_run_stats.json` | All numbers of the run |
| `rxnav_cache.json.gz` | The RxNav answers, so the notebook runs offline |

## Using the ATC classes in another notebook

1. Load the file:

```python
import pandas as pd

review_atc = pd.read_csv('atc-mapping/outputs/scope_review_atc.csv')
```

2. Join it to your results by `review_id`.
3. For the drug, use the column `atc_drug_name`, not `drug_name`: it keeps the brand (*Mirena*) when the clean data kept the generic name.

## How to run

**Restart & Run All** (about 10 seconds with the cache). The notebook reads the clean data from `../data-cleaning-and-lsh/outputs` or `../data/raw` (or from `/kaggle/input` on Kaggle). Without the clean data it falls back to the raw UCI files in `data/raw` and repeats the exact deduplication of the data cleaning. Requires `numpy`, `pandas`, `pyarrow` and `requests` (only for names missing from the cache).
