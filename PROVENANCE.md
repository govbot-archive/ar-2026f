# Provenance: Arkansas 2026 Fiscal Session

This repo is the archive of one finished legislative session: **Arkansas 2026 Fiscal Session**
(OpenStates session id `2026F`, 2026-04-08 to 2026-05-01). It holds only that session's folder:

    country:us/state:ar/sessions/2026F/

| | |
|---|---|
| Bills | 279 |
| Bills with roll-call votes | 193 |
| Roll-call votes | 387 |
| Bills with extracted text | 279 |
| Checked against | OpenStates' bulk export (generated 2026-06-09): 279 bills, every one here. The export has no votes (OpenStates began collecting Arkansas votes on 2026-10-26); this repo has 387, all with voters |
| Scraped | run [46284614613](https://github.com/govbot-archive/ar-2026f-scraper/actions/runs/46284614613), 2026-11-29, on a GitHub-hosted runner: OpenStates' `ar` scraper, `bills` |
| Raw scrape | [`govbot-archive/ar-2026f-scraper`](https://github.com/govbot-archive/ar-2026f-scraper) @ [`2404a53f`](https://github.com/govbot-archive/ar-2026f-scraper/tree/2404a53fafbf44edb9ac2e2c76deb4a07dbc9249) |
| Formatted | run [46284974534](https://github.com/govbot-archive/ar-2026f/actions/runs/46284974534), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/ar-2026f`, the scraper repo from `govbot-openstates-scrapers/ar-2026f-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/ar-2026f-scraper` and `govbot-data/ar-2026f`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
