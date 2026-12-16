# What Makes Restaurant Customers Unhappy?

Turning Yelp reviews into feedback restaurants can act on.

Data Management and Visualisation project, MSc Artificial Intelligence, UWE Bristol.

## The problem

Restaurants get thousands of online reviews but rarely have time to read them. A star rating tells an owner that customers are unhappy, not why. One review also often mixes praise and complaints, for example "great food but the service was slow".

This project reads the text of every review sentence by sentence, finds which aspects of the visit (food, service, wait time, price and so on) customers complain about, ranks them by how much they are associated with lower ratings, and produces a short feedback section for each restaurant.

## Research questions

1. What do customers complain about most in negative restaurant reviews?
2. Which complaints are linked to the biggest drop in stars?
3. Are those complaints getting better or worse over time?
4. Can we give each restaurant its own top 3 issues and suggested actions?

Stakeholder: the Illinois Restaurant Association, plus restaurant owners, managers and staff.

## Main results (Illinois, 2015 to 2019)

| Rank | Aspect | Reviews complaining | Stars lower when complained about | Issue score | Trend (last 12 months vs before) |
|---|---|---|---|---|---|
| 1 | Food | 35.7% | 2.2 | 0.78 | stable (-0.1 pp) |
| 2 | Service | 25.4% | 2.6 | 0.65 | worse (+2.6 pp) |
| 3 | Order accuracy | 14.4% | 2.2 | 0.32 | slightly up (+1.8 pp) |
| 4 | Wait time | 13.1% | 2.2 | 0.29 | slightly up (+1.5 pp) |
| 5 | Cleanliness | 9.0% | 2.2 | 0.19 | stable (+0.7 pp) |

- Food is the most common complaint.
- Service has the largest rating drop per complaint and is the only issue clearly getting worse: about 22% of reviews complained about it in 2015, about 28% at the end of 2019.
- Wait time and order accuracy are mentioned almost only when something goes wrong.
- 191 restaurants with at least 30 usable reviews each get their own top 3 issues, two customer quotes per issue and a suggested action.

Issue score = share of reviews complaining x rating drop. It can be read as the average number of stars lower per review linked to that issue. These are associations, not proven causes.

## Data

Source: [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/), files `yelp_academic_dataset_business.json` and `yelp_academic_dataset_review.json`.

The dataset is not included in this repository. Its licence allows academic use only and does not allow redistribution. Download it yourself and put the two JSON files in a folder called `yelp_data` next to this repository folder, because the notebooks read from `../yelp_data/`.

From raw data to analysis:

| Stage | Reviews |
|---|---|
| All reviews | 6,990,280 |
| Restaurant reviews (category contains "Restaurant", 52,286 businesses) | 4,724,684 |
| Full years 2015 to 2019 | 2,754,649 |
| After cleaning | 2,744,497 |
| Illinois (878 restaurants) | 22,503 |
| Text sentiment agrees with stars | 19,425 |

Why 2015 to 2019: earlier years have few reviews, 2020 and 2021 are disrupted by COVID-19, and 2022 only has 19 days.

Why Illinois: scoring every sentence with a local language model takes hours, so we needed a smaller region we could analyse completely. In this dataset Illinois is mostly the St. Louis metro-east (Edwardsville, Belleville, Fairview Heights, O'Fallon, Alton).

## Pipeline

1. Import the JSON files, keep restaurants, join each review with its restaurant details, save as Parquet.
2. Data quality checks on six dimensions: completeness, uniqueness, validity, consistency, accuracy, timeliness.
3. Cleaning: remove duplicates (same user, same restaurant, same text, keeping the oldest copy) and non-English reviews.
4. Narrow to Illinois.
5. Split each review into sentences, also splitting on "but", so "great food but slow service" gives two parts.
6. Score each sentence as positive, neutral or negative with a local LLM (Llama 3.1 8B through Ollama). VADER is run as a comparison.
7. Combine sentence scores into one review score and keep reviews where the text agrees with the stars (1 to 2 stars negative, 3 neutral, 4 to 5 positive). Reviews that disagree go to a mismatch report instead of being deleted.
8. Tag each positive or negative sentence with up to 2 of 9 aspects using a zero-shot model, with no keyword lists.
9. Rank issues overall and per restaurant, and write the feedback report.

Each stage saves its output as Parquet (`merged_dataset`, `checked_dataset`, `clean_dataset`, `clean_dataset_IL`, then the analysis tables), so any step can be re-run without redoing the earlier ones. Model results are cached per sentence and checkpointed every 2,000 sentences, so an interrupted run carries on where it stopped.

## Notebooks

| Notebook | What it does | Output |
|---|---|---|
| 1 data importing | Loads the JSON files, filters restaurants, merges reviews with business details, keeps 2015 to 2019 | `merged_dataset.parquet` |
| 2 data checks | Data quality checks on the six dimensions, language detection, location check against GeoNames | `checked_dataset.parquet` |
| 3 data cleaning | Removes duplicates and non-English reviews, reviews per state, Illinois subset | `clean_dataset.parquet`, `clean_dataset_IL.parquet` |
| 4 textual analysis | First exploration: VADER on a 100,000 review sample, common complaint phrases, word cloud | charts only |
| 5 textual analysis aspects | Final analysis: sentences, LLM sentiment, text vs stars, aspect tagging, issue ranking, trends, feedback report | tables in `data/`, report in `outputs/` |

Run them in order. In notebook 5, set `SENT_METHOD = "llm"` or `"vader"` in the config cell. Each method writes to its own folders (`data/llm/`, `outputs/llm/` and so on), so the runs never overwrite each other.

## Models

| Task | Model |
|---|---|
| Language detection | fast-langdetect (fastText lid.176) |
| Sentence sentiment, baseline | VADER (word list and rules) |
| Sentence sentiment, final | Llama 3.1 8B, run locally with Ollama |
| Aspect tagging | Zero-shot classification, `MoritzLaurer/deberta-v3-base-zeroshot-v2.0` (Hugging Face) |

VADER vs LLM on the Illinois sentences:

| | VADER | Local LLM |
|---|---|---|
| Time for 166,800 sentences | seconds | 2 h 37 min (RTX 4060 laptop GPU) |
| Negative sentences found | 15.0% | 28.0% |
| Reviews where text agrees with stars | 74.9% | 86.3% |

The two methods label 40.9% of sentences differently. VADER misses phrases like "it didn't live up to its hype" and reads "the brownies were to die for" as negative. We use the LLM for the final results.

## Outputs

Notebook outputs and generated files are not included in this repository, because they contain review text from the Yelp dataset. They are created when you run notebook 5:

- `outputs/llm/feedback_report.md`: top issues for all Illinois restaurants, then one section per restaurant with its top 3 issues, how many reviews complain, how much lower those reviews are rated, a warning if the issue is getting worse, two customer quotes and a suggested action.
- `outputs/llm/business_top_issues.csv`: 485 restaurant and issue rows, one per ranked issue.
- Charts: polarity vs stars, issue ranking, complaint share over time.

## How to run

Python 3.12 or later.

```
pip install -r requirements.txt
```

For the LLM sentiment step:

1. Install Ollama from ollama.com
2. Run `ollama pull llama3.1:8b`
3. Keep Ollama running while notebook 5 runs

A GPU is strongly recommended for notebook 5. On a laptop RTX 4060 the LLM step took 2 h 37 min and the zero-shot tagging about 14 min.

## Ethics and governance

- The Yelp data is used for academic purposes only and is not redistributed.
- Users appear only as anonymous IDs. We report patterns and short quotes, not people.
- The LLM runs locally, so review text never leaves the machine and no third-party AI API is used.
- A restaurant only gets feedback with at least 30 usable reviews, and an issue is only ranked with at least 5 complaints, so one angry reviewer cannot define a restaurant.
- Excluded reviews are kept in a mismatch report, not deleted.

## Limitations

- Only one state, and in this dataset Illinois is mostly the St. Louis metro-east, not Chicago.
- Data from 2015 to 2019, so the feedback may be out of date.
- English reviews only.
- Most 3-star reviews are excluded, because only 10% of them agree with their text.
- Keeping only reviews where text and stars agree makes the rating drop similar across aspects, so the ranking mostly reflects how often each complaint appears.
- The LLM still makes mistakes, for example it scored "This place really is terrible" as positive.
- 20.3% of sentences fit no aspect, and some tags are wrong (a "soggy bun" tagged as cleanliness). Long waits sometimes end up under order accuracy.
- City spelling variants (O'Fallon / O Fallon) and one Canadian province (AB) are left in the data.
- Reviewers tend to be very happy or very unhappy (self-selection bias).
