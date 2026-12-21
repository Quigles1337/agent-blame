# AI co-authorship on GitHub over time

Generated 2026-12-21 by [`scripts/trends.mjs`](../scripts/trends.mjs); refreshed weekly by [`trends.yml`](../.github/workflows/trends.yml). Raw numbers in [`trends.json`](trends.json).

![Commits per month by agent](trends.svg)

## Indexed commits per month

Commits indexed by GitHub search whose message matches each agent's query (below), by committer date. † marks a partial count: GitHub's search timed out before scanning everything (`incomplete_results: true`), so the true number is higher by an unknown factor.

| Month | Claude Code | GitHub Copilot | OpenAI Codex | Cursor | Aider | Devin | Gemini | Jules |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2025-06 | 245,557† | 45,185† | 17† | 4,920† | 6,229 | 104† | 5,350† | 2,681† |
| 2025-07 | 441,463† | 64,840† | 14† | 13,116† | 15,416† | 702† | 18,263† | 2,476† |
| 2025-08 | 528,062† | 67,806† | 45† | 7,025† | 17,180† | 167† | 33,491† | 2,688† |
| 2025-09 | 490,394† | 75,713† | 1,613† | 9,047† | 13,426 | 126† | 31,915† | 3,101 |
| 2025-10 | 808,535† | 106,005† | 4,351† | 10,615† | 14,126 | 108† | 34,880† | 3,469 |
| 2025-11 | 979,360† | 126,275† | 933† | 8,229† | 17,239 | 102† | 33,270 | 2,820† |
| 2025-12 | 1,445,601† | 103,898† | 929† | 9,389† | 12,595 | 106† | 33,072† | 5,888† |
| 2026-01 | 2,493,633† | 131,319† | 3,719† | 24,241† | 10,987 | 124† | 28,366† | 13,055† |
| 2026-02 | 1,364,479† | 234,009† | 35,426† | 548,038† | 12,088 | 2,676† | 25,891† | 24,816† |
| 2026-03 | 5,847,763† | 430,040† | 72,210† | 22,173† | 20,027 | 3,084† | 29,789† | 28,320† |
| 2026-04 | 8,963,910† | 525,294† | 87,766† | 25,167† | 24,187 | 2,868† | 22,167† | 26,964 |
| 2026-05 | 4,697,284† | 575,983† | 96,795† | 916,882† | 29,040 | 959† | 20,694† | 25,275 |
| 2026-06 | 9,460,605† | 322,295† | 163,120† | 867,996† | 23,920† | 664† | 12,041 | 22,892† |
| 2026-07 | 14,019,067† | 304,763† | 100,250† | 1,181,595† | 27,943 | 1,008† | 6,409† | 21,235† |
| 2026-08 | 10,153,959† | 224,671† | 88,915† | 1,311,102† | 29,263 | 872† | 1,700 | 21,833 |
| 2026-09 | 9,268,342† | 331,917† | 122,625† | 639,972† | 33,044 | 1,124† | 1,215 | 24,310† |
| 2026-10 | 18,862,073† | 684,576† | 229,325† | 729,443† | 43,950 | 1,637† | 1,174 | 23,560 |
| 2026-11 | 17,521,238† | 555,689† | 297,630† | 470,540† | 50,904 | 1,957† | 2,687 | 6,528† |
| 2026-11 vs 2026-10 | -7.1% | -19% | +30% | -35% | +16% | +20% | +129% | -72% |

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
| Claude Code | 17,521,238† | 35,949,257 | 5 of 5 |
| GitHub Copilot | 555,689† | 979,685 | 5 of 5 |
| OpenAI Codex | 297,630† | 381,201 | 5 of 5 |
| Cursor | 470,540† | 889,030 | 5 of 5 |
| Devin | 1,957† | 1,885 | 3 of 5 |
| Jules | 6,528† | 6,288 | 2 of 5 |

<sub>175 search requests, 1 retries, 1 secondary-limit pauses; pace 40 s.</sub>
