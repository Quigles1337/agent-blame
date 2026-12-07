# AI co-authorship on GitHub over time

Generated 2026-12-07 by [`scripts/trends.mjs`](../scripts/trends.mjs); refreshed weekly by [`trends.yml`](../.github/workflows/trends.yml). Raw numbers in [`trends.json`](trends.json).

![Commits per month by agent](trends.svg)

## Indexed commits per month

Commits indexed by GitHub search whose message matches each agent's query (below), by committer date. † marks a partial count: GitHub's search timed out before scanning everything (`incomplete_results: true`), so the true number is higher by an unknown factor.

| Month | Claude Code | GitHub Copilot | OpenAI Codex | Cursor | Aider | Devin | Gemini | Jules |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2025-06 | 222,484† | 43,599† | 16† | 8,941† | 6,218 | 104† | 5,359 | 3,181 |
| 2025-07 | 449,848† | 60,440† | 34† | 13,586† | 15,410 | 710† | 18,073 | 2,449 |
| 2025-08 | 486,794† | 63,523† | 43† | 13,900† | 17,097 | 166† | 32,425 | 2,678 |
| 2025-09 | 506,214† | 75,584† | 1,554† | 8,088† | 13,326 | 126 | 30,788† | 3,095 |
| 2025-10 | 850,102† | 110,652† | 4,286† | 8,927† | 14,010 | 108 | 33,864 | 3,405† |
| 2025-11 | 963,377† | 125,084† | 997† | 8,464† | 17,249 | 102† | 32,289 | 2,834† |
| 2025-12 | 1,397,217† | 115,601† | 916 | 9,224† | 12,727 | 106 | 31,873† | 5,894† |
| 2026-01 | 3,185,849† | 125,336† | 3,832† | 28,990† | 11,942 | 124 | 27,958 | 13,212 |
| 2026-02 | 3,967,019† | 195,712† | 33,901† | 522,845† | 12,921 | 2,565† | 25,452† | 24,926 |
| 2026-03 | 4,063,662† | 435,725† | 84,686† | 23,208† | 20,327 | 3,148† | 28,590 | 28,478 |
| 2026-04 | 6,581,273† | 723,051† | 55,643† | 24,391† | 24,301 | 2,796† | 21,073† | 27,362 |
| 2026-05 | 5,503,392† | 591,662† | 61,645† | 960,397† | 29,229 | 1,088† | 19,876† | 25,954 |
| 2026-06 | 7,682,857† | 247,363† | 133,644† | 1,069,929† | 24,211 | 668† | 11,448 | 22,459† |
| 2026-07 | 13,102,432† | 316,012† | 88,104† | 1,283,809† | 27,979 | 992† | 6,048 | 21,521 |
| 2026-08 | 9,083,752† | 295,053† | 99,040† | 1,317,698† | 29,398 | 880† | 1,561 | 21,983† |
| 2026-09 | 7,780,686† | 297,764† | 121,856† | 996,683† | 33,349 | 1,260† | 1,141 | 24,241† |
| 2026-10 | 18,358,356† | 453,316† | 276,670† | 757,930† | 44,393 | 1,368† | 1,033 | 23,989† |
| 2026-11 | 25,858,703† | 797,679† | 354,037† | 611,264† | 51,426 | 1,969† | 2,575 | 6,648† |
| 2026-11 vs 2026-10 | +41% | +76% | +28% | -19% | +16% | +44% | +149% | -72% |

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

## Calibration: 2026-11 split into weeks

Whether `total_count` can be trusted is checked each run: the latest month is re-counted as the sum of 7-day windows for every agent whose monthly query was flagged incomplete. A weekly sum far above the monthly figure shows how much the monthly search was cut short; a complete weekly window (no †) is exact as far as the index goes.

| Agent | Monthly total_count | Sum of weekly windows | Weekly windows flagged incomplete |
| --- | ---: | ---: | ---: |
| Claude Code | 25,858,703† | 41,490,982 | 5 of 5 |
| GitHub Copilot | 797,679† | 993,518 | 5 of 5 |
| OpenAI Codex | 354,037† | 353,918 | 5 of 5 |
| Cursor | 611,264† | 841,511 | 5 of 5 |
| Devin | 1,969† | 1,981 | 5 of 5 |
| Jules | 6,648† | 6,593 | 1 of 5 |

<sub>175 search requests, 1 retries, 1 secondary-limit pauses; pace 40 s.</sub>
