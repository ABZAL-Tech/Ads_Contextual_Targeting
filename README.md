# AtomicAds Contextual Targeting Feedback Loop

## Problem
A US homebuilder wants to reach people likely to buy a home in 6-18 months. Ads are served
on pages matched by a 1,000-entry target list. This project scores pages, finds wasted
matches (precision), finds missed pages (recall) and proposes target-list changes for a
human to approve.

## Quick start
```bash
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python src/main.py
```
Python 3.10+. The first run downloads `all-MiniLM-L6-v2` (about 90 MB) from Hugging Face;
later runs use the local copy. No API keys or paid services.

Before crawling, put a contact address in `user_agent` in `src/config.py`.

| Option | Effect |
|---|---|
| `--no-crawl` | No network fetches; reuses cached pages if any |
| `--no-semantic` | Skip the Sentence Transformer |
| `--max-crawl N` | Fetch at most N uncertain URLs, highest traffic first |
| `--relevant-min 70 --review-min 40` | Change thresholds |

**Data:** put `target_list.csv` (column `target`), `match_log.csv` and `miss_log.csv`
(columns `url,sampled_count`) in `data/`. `sampled_count` is a 1-in-10 sample.

> **About the committed outputs:** they were produced with `--no-crawl` in an environment
> that could not reach Hugging Face or the logged websites. They use keyword rules and
> TF-IDF only. Run `python src/main.py` on an open network to add embeddings and crawling.

## Architecture
```
data_loader -> url_preprocessor -> relevance_scorer --uncertain--> web_crawler -> content_extractor
                                        |                                              |
                                        +<----------------- rescore -------------------+
                                        v
                        match_auditor (precision)   miss_miner (recall)
                                        \               /
                                     recommendation_engine -> evaluation -> outputs/
```

| Module | Role |
|---|---|
| `config.py` | Thresholds, weights, crawl and recommendation rules |
| `lexicon.py` | Topic phrases, negative caps, keyword traps, domain priors |
| `data_loader.py` | Loads and validates; never drops rows |
| `url_preprocessor.py` | Normalises; splits domain/section/subsection/slug; drops dates, ids, hashes, extensions; expands abbreviations; stems |
| `relevance_scorer.py` | Keyword score, TF-IDF, embeddings, blend, vetoes, reasons |
| `web_crawler.py` | robots.txt, 1 request/s/domain, cache, status for every URL |
| `content_extractor.py` | Boilerplate removal; paywall and JavaScript-shell detection |
| `match_auditor.py` | Longest-prefix attribution and per-target aggregation |
| `miss_miner.py` | Site / section / page promotion |
| `recommendation_engine.py` | Removals, narrower replacements, additions, projected impact |
| `evaluation.py` | Report, charts, labelling sample |
| `main.py` | Runs everything |

## Key decisions
- **Rules carry most of the weight (0.65).** URLs are short and there are no labels, so an
  inspectable rule beats a model nobody can train or check. TF-IDF (0.15) and embeddings
  (0.20) adjust it. Without the model, the weights are renormalised.
- **MiniLM** is small, runs on CPU and suits short text.
- **Negatives are caps, not subtractions**, so many property words cannot outvote
  "rental" or "non-US".
- **Listing URLs are treated differently.** Their words are place names, so
  `hollywood_fl` or `royal-oak_mi` must not trigger celebrity vetoes.
- **Prefix matching on whole path segments**, verified on the data: it explains all 10,000
  matches and none of the 10,000 misses.
- **NLTK's Porter stemmer** needs no corpus download. Words whose stems collide
  (house/housing, list/listing) are matched exactly.

## Outputs (`outputs/`)
| File | Content |
|---|---|
| `scored_matches.csv` | url, score, scored_from, reason, matched_target |
| `scored_misses.csv` | url, score, scored_from, reason |
| `recommendations.csv` | target, action, level, score, url_count, sampled_count, reason |
| `evaluation_report.md`, `.png` | Sanity checks and charts |
| `details/` | Component scores, crawl status, per-target audit, projected impact, run summary, labelling sample |

In `recommendations.csv`, `score` is the traffic-weighted mean relevance, so a removed
*site or section* can score above 40: it is removed for its irrelevant traffic share.
`url_count` and `sampled_count` cover the logged URLs under that entry.

## Measuring accuracy
There is no ground truth, so no accuracy is claimed. To get one: fill `human_label`
(`relevant`/`irrelevant`) in `outputs/details/review_sample.csv`, save it as
`data/labels.csv`, and re-run. The report then shows precision and recall. The sample is
stratified by log and class, so weight the strata before quoting population figures.

## Tests
```bash
python -m pytest -q
```

## Limitations and assumptions
- A target matches itself and everything below it. Page entries therefore also match
  child URLs, and the list cannot express exclusions ("zillow.com except /rentals").
- Non-US domains are treated as out of geography, including US-themed pages on them.
- Lexicon and domain priors were hand-written while looking at this data, so results on
  it are optimistic. New publishers need new entries.
- English only. Celebrity names without a trigger word are not recognised.
- Sites may block crawlers; those URLs keep their URL score and record the reason.
- 702 of 1,000 targets had no traffic in the sample and were not judged.
- Single process, in memory: fine for 20,000 URLs; millions need chunking.
