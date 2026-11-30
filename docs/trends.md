# AI co-authorship on GitHub over time

Generated 2026-11-30 by [`scripts/trends.mjs`](../scripts/trends.mjs); refreshed weekly by [`trends.yml`](../.github/workflows/trends.yml). Raw numbers in [`trends.json`](trends.json).

![Commits per month by agent](trends.svg)

## Indexed commits per month

Commits indexed by GitHub search whose message matches each agent's query (below), by committer date. † marks a partial count: GitHub's search timed out before scanning everything (`incomplete_results: true`), so the true number is higher by an unknown factor.

| Month | Claude Code | GitHub Copilot | OpenAI Codex | Cursor | Aider | Devin | Gemini | Jules |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2025-05 | 43,718† | 36,609† | 6† | 222† | 5,682 | 490† | 469† | 2,064 |
| 2025-06 | 243,397† | 45,313† | 16† | 10,835† | 6,209 | 104 | 5,296 | 3,182 |
| 2025-07 | 403,009† | 60,820† | 35 | 13,753† | 15,379† | 707† | 17,660† | 2,444 |
| 2025-08 | 505,367† | 66,896† | 45 | 14,163† | 17,081 | 162† | 31,818† | 2,679 |
| 2025-09 | 529,228† | 75,055† | 1,565† | 8,962† | 13,479 | 126† | 30,326† | 3,085 |
| 2025-10 | 909,313† | 109,827† | 4,300† | 10,627† | 13,955 | 108† | 33,426† | 3,425† |
| 2025-11 | 1,028,217† | 124,030† | 1,219† | 8,299† | 17,200 | 102 | 31,799† | 2,845 |
| 2025-12 | 1,411,864† | 111,387† | 907† | 9,256† | 12,669 | 106† | 31,316† | 5,908† |
| 2026-01 | 3,068,382† | 127,994† | 3,922† | 27,623† | 13,296 | 124† | 27,394† | 13,156† |
| 2026-02 | 4,486,203† | 229,358† | 30,911† | 561,500† | 13,992 | 2,584† | 24,790† | 24,904† |
| 2026-03 | 7,050,294† | 464,691† | 73,138† | 21,881† | 20,335 | 3,088† | 27,759† | 28,396† |
| 2026-04 | 7,431,224† | 745,874† | 77,635† | 24,100† | 24,316 | 2,841† | 21,030 | 27,310 |
| 2026-05 | 5,873,242† | 523,874† | 95,514† | 699,817† | 29,231 | 1,080† | 20,213 | 25,194 |
| 2026-06 | 9,731,761† | 312,457† | 118,323† | 969,743† | 24,313 | 669† | 11,391† | 23,011 |
| 2026-07 | 13,279,512† | 298,559† | 98,641† | 1,369,689† | 27,971 | 938† | 5,996 | 21,241† |
| 2026-08 | 10,859,672† | 303,012† | 101,702† | 1,250,538† | 29,514 | 877† | 1,541 | 22,084† |
| 2026-09 | 8,877,609† | 366,255† | 116,358† | 947,466† | 33,590 | 1,139† | 1,118 | 24,766 |
| 2026-10 | 11,460,058† | 740,720† | 321,825† | 1,015,816† | 44,918 | 1,056† | 1,020 | 23,866† |
| 2026-10 vs 2026-09 | +29% | +102% | +177% | +7.2% | +34% | -7.3% | -8.8% | -3.6% |

## Queries

One commit-search query per agent and month, `<query> committer-date:<first day>..<last day>`; the number is the API's `total_count`. The same table is exported as `AGENT_QUERIES` from `scripts/trends.mjs` and quoted in the README.

| Agent | id | Query |
| --- | --- | --- |
| Claude Code | `claude` | `"Co-authored-by: Claude"` |
| GitHub Copilot | `copilot` | `"Co-authored-by: Copilot"` |
| OpenAI Codex | `codex` | `"Co-authored-by: Codex"` |
| Cursor | `cursor` | `"Co-authored-by: Cursor"` |
| Aider | `aider` | `"(aider)"` |
| Devin | `devin` | `"Co-authored-by: devin-ai-integration"` |
| Gemini | `gemini` | `"Co-authored-by: gemini-code-assist"` |
| Jules | `jules` | `"Co-authored-by: google-labs-jules"` |

## Methodology and caveats

- Source: the GitHub REST commit search API (`GET /search/commits`), which indexes commits on the default branch of repositories GitHub has indexed; forks and other branches are not counted, and private repositories are invisible.
- A commit counts for an agent when its message matches the agent's query as a phrase. Trailers are voluntary and some workflows strip them, so every number is a lower bound on the agent's real activity, and the queries do not cover agents that commit under their own author identity without a trailer.
- Windows are calendar months by committer date (`committer-date:YYYY-MM-01..YYYY-MM-DD`), oldest to newest; the current, incomplete month is left out. Each number is the API's `total_count`, which is not capped at 1,000 (values in the millions are returned).
- GitHub limits the time a search may take. When a query exceeds it the response carries `incomplete_results: true` and `total_count` is only what was found before the cut-off; such cells are marked † and understate the truth by an unknown factor. Every `"Co-authored-by: ..."` phrase query observed so far times out, whatever the result size (the phrase is scanned across the whole index), while the single-token `"(aider)"` query completes. The weekly-split calibration below measures the gap for the latest month.
- Partial counts of the same query vary from run to run by tens of percent, so month-over-month changes of the † series should be read as noise unless they are large.
- Requests are paced (30 s apart, slower after a secondary rate limit; 20 s apart already trips GitHub's secondary limit for these queries) and retried with back-off on 403/429, using the Retry-After header when GitHub sends one.

## Calibration: 2026-10 split into weeks

Whether `total_count` can be trusted is checked each run: the latest month is re-counted as the sum of 7-day windows for every agent whose monthly query was flagged incomplete. A weekly sum far above the monthly figure shows how much the monthly search was cut short; a complete weekly window (no †) is exact as far as the index goes.

| Agent | Monthly total_count | Sum of weekly windows | Weekly windows flagged incomplete |
| --- | ---: | ---: | ---: |
| Claude Code | 11,460,058† | 35,638,476 | 5 of 5 |
| GitHub Copilot | 740,720† | 789,428 | 5 of 5 |
| OpenAI Codex | 321,825† | 325,563 | 4 of 5 |
| Cursor | 1,015,816† | 1,126,809 | 5 of 5 |
| Devin | 1,056† | 1,061 | 3 of 5 |
| Jules | 23,866† | 24,039 | 0 of 5 |

<sub>175 search requests, 1 retries, 1 secondary-limit pauses; pace 40 s.</sub>
