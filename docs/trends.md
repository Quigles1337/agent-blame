# AI co-authorship on GitHub over time

Generated 2026-12-14 by [`scripts/trends.mjs`](../scripts/trends.mjs); refreshed weekly by [`trends.yml`](../.github/workflows/trends.yml). Raw numbers in [`trends.json`](trends.json).

![Commits per month by agent](trends.svg)

## Indexed commits per month

Commits indexed by GitHub search whose message matches each agent's query (below), by committer date. † marks a partial count: GitHub's search timed out before scanning everything (`incomplete_results: true`), so the true number is higher by an unknown factor.

| Month | Claude Code | GitHub Copilot | OpenAI Codex | Cursor | Aider | Devin | Gemini | Jules |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2025-06 | 251,936† | 44,257† | 12† | 10,790† | 6,220† | 104† | 5,288† | 3,183† |
| 2025-07 | 443,807† | 58,121† | 35† | 13,816† | 15,273† | 711† | 17,939† | 2,467† |
| 2025-08 | 522,901† | 67,217† | 45† | 14,074† | 17,172 | 166† | 32,886 | 2,664† |
| 2025-09 | 518,887† | 75,513† | 1,565† | 8,973† | 13,429 | 126† | 30,490† | 3,085† |
| 2025-10 | 741,824† | 111,646† | 4,276† | 9,703† | 14,048 | 108† | 34,100† | 3,466 |
| 2025-11 | 947,086† | 127,004† | 1,221† | 7,040† | 17,231 | 102† | 32,620† | 2,822 |
| 2025-12 | 1,446,090† | 108,343† | 916† | 9,388† | 12,604 | 106† | 30,124† | 5,899† |
| 2026-01 | 2,694,322† | 121,089† | 3,710† | 28,683† | 11,185 | 124† | 27,500† | 13,222 |
| 2026-02 | 4,160,479† | 226,285† | 34,234† | 300,239† | 12,194 | 2,614† | 25,861† | 24,903 |
| 2026-03 | 6,776,656† | 381,722† | 69,737† | 18,378† | 20,316 | 2,875† | 28,991† | 28,340 |
| 2026-04 | 7,546,442† | 741,251† | 85,287† | 23,089† | 24,310 | 2,925† | 20,934† | 27,198 |
| 2026-05 | 8,078,871† | 492,386† | 79,438† | 899,089† | 29,157 | 1,102† | 20,535† | 25,240† |
| 2026-06 | 6,635,963† | 321,569† | 160,947† | 513,253† | 23,979 | 653† | 11,685† | 22,971† |
| 2026-07 | 9,441,696† | 307,644† | 111,154† | 1,512,889† | 27,938 | 1,036† | 6,200 | 21,187† |
| 2026-08 | 7,457,254† | 296,531† | 107,244† | 1,260,449† | 29,206 | 876† | 1,628 | 21,981† |
| 2026-09 | 13,440,565† | 370,875† | 133,226† | 619,749† | 33,237 | 1,091† | 1,175 | 24,791 |
| 2026-10 | 14,555,354† | 477,859† | 214,962† | 884,369† | 44,222 | 1,890† | 1,174 | 22,992† |
| 2026-11 | 17,043,371† | 796,391† | 281,019† | 550,345† | 51,751 | 1,976† | 2,750 | 6,594 |
| 2026-11 vs 2026-10 | +17% | +67% | +31% | -38% | +17% | +4.6% | +134% | -71% |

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
| Claude Code | 17,043,371† | 42,727,735 | 5 of 5 |
| GitHub Copilot | 796,391† | 1,039,990 | 5 of 5 |
| OpenAI Codex | 281,019† | 375,547 | 5 of 5 |
| Cursor | 550,345† | 896,108 | 5 of 5 |
| Devin | 1,976† | 1,907 | 5 of 5 |

<sub>170 search requests, 1 retries, 1 secondary-limit pauses; pace 40 s.</sub>
