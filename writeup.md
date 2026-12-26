# Contextual Targeting Feedback Loop: write-up

## 1. Approach
Each URL is split into domain and path words. A score (0-100) blends keyword rules on the
eight campaign topics, TF-IDF similarity and MiniLM sentence-embedding similarity to topic
descriptions. Rental, commercial, non-US and off-topic signals cap the score. Phrases such
as "home alone", "homemade" or "waffle house" are neutralised first. URLs with a middling
score or too little information are crawled; content then counts 65% and the URL 35%.
Thresholds: 70+ relevant, 40-69 review, below 40 not relevant.

**Matching:** the longest target equal to the URL or a whole-segment prefix of it.
**Removal:** an entry goes if 50%+ of its sampled traffic is irrelevant, or if 20%+ is and
it can be cleanly replaced by narrower relevant paths.
**Addition:** a site needs 5+ relevant pages and 80% relevance; a section 3+ and 75%,
by both page count and traffic, judged over matches and misses together. Otherwise only
the individual page is added.

## 2. Results of the included run
**This run used keyword rules and TF-IDF only.** The embedding model and the websites
were unreachable, so no page was crawled and 1,082 uncertain URLs are still unverified.

| | Relevant | Needs review | Not relevant |
|---|---|---|---|
| Matched (10,000) | 9,244 | 157 | 599 |
| Missed (10,000) | 34 | 100 | 9,866 |

Recommendations: 70 removals (6 site, 22 section, 42 page) and 87 page additions, 55 of
which are narrower replacements under removed entries.

| Logged sampled traffic, model-scored | Current | Proposed |
|---|---|---|
| Matched impressions | 193,125 | 184,581 |
| Relevant | 175,844 | 176,190 |
| Irrelevant | 13,292 | 4,910 |
| Irrelevant share | 6.9% | 2.7% |

These figures are **not accuracy**: the same model proposes the changes and judges them,
on the data it was tuned on.

**Largest removals:** goodhousekeeping.com/home (cleaning, crafts), remax.ca (Canada),
homesandgardens.com/kitchens (cleaning how-tos), cnet.com/home/smart-home,
rightmove.co.uk (UK).

**Needs a human decision:** zillow.com. 37% of its sampled traffic scores irrelevant,
mostly rentals, but replacing it would need city-by-city page entries that miss new
cities and still prefix-match rentals. It is kept; an exclusion rule for rentals is the fix.

**Recall is modest.** The miss log is mostly recipes, sport, games and news. No section
passed the bar (yahoo.com/finance/real-estate reached 6 of 9), and most single-page adds
carry little traffic.

## 3. Production loop
**Schedule.** Daily: score new URLs, refresh counts. Weekly: audit, mine, open a change
request. Quarterly: review lexicon, thresholds and a labelled sample.

**Thresholds.** As in section 1, plus proposed guards not yet coded: act only after a
signal holds for two weekly runs over a 28-day window with 100+ sampled impressions.

**Human approval.** A reviewer sees each change with reason, traffic and example URLs.
Nothing is applied automatically. Lists are versioned for one-step rollback.

**Topic drift.** The campaign brief and lexicon are the fixed reference; the system never
learns new topics from its own matches. Cap changes at 5% of traffic per week, keep a
frozen labelled set as a regression test, and alert when score distributions shift.

**Crawling and caching.** robots.txt, a descriptive User-Agent, 1 request/s/domain.
Every response, including failures, is cached by URL hash; transient failures retry after
a day. After 5 consecutive block or connection errors a domain is skipped for the run.
Production should add cache expiry for successful pages (not yet coded).

**Failures.** Dead link, blocked, paywall, JavaScript-only, timeout and robots refusal are
each recorded; the URL keeps its URL score and says why.

**Monitoring.** Daily: irrelevant share, unmatched relevant traffic, review-queue size,
crawl success, unknown-domain volume. Campaign: run a holdout on the old list and compare
CTR, qualified site visits, lead-form submissions and cost per lead.

## 4. Cost and latency at 100 million bid requests
Assumptions, to be replaced with production figures: 1-5 million unique URLs (these logs
average about 150 requests per URL, but are probably head-heavy); 5.4% need a crawl (as
here); an 8-vCPU machine at about $0.40/hour.

| Stage | Estimate | Basis |
|---|---|---|
| Bid-time decision | microseconds | a few hash lookups against the approved list; no model |
| Rules + TF-IDF | 8-40 minutes | measured about 2,300 URLs/s on this machine |
| Embeddings | 0.3-3 hours | assumed 500-2,000 URLs/s on CPU; not measured |
| Crawl | 54k-270k pages; 1.5-7 hours | bounded by the busiest domain (about 9% of fetches) |
| Cache storage | 1-14 GB | assumed 20-50 KB compressed per page |
| Compute cost | about $1-5 for a full cold run | hours above at the assumed rate |

Daily incremental runs are much cheaper because only new URLs are processed. At this scale
the pipeline needs chunked processing, a shared cache and a distributed per-domain queue.

## 5. Next steps
Label the review sample and report precision/recall; run with crawling and embeddings and
re-check thresholds; add exclusion and exact-match rules to the target format.
