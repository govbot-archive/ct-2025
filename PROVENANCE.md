# Provenance: Connecticut 2025 Regular Session

This repo is the archive of one finished legislative session: **Connecticut 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-08 to 2025-06-04). It holds only that session's folder:

    country:us/state:ct/sessions/2025/

| | |
|---|---|
| Bills | 4,076 |
| Bills with roll-call votes | 406 |
| Roll-call votes | 807 |
| Bills with extracted text | 0 |
| Checked against | OpenStates' bulk export (generated 2026-03-14): 4,076 bills, every one here; 864 roll-call votes, of which this repo has 807 (see Known gaps) |
| Seeded | 2026-11-29: rebuilt from [`govbot-history/ct-legislation-scraper`](https://github.com/govbot-history/ct-legislation-scraper) @ [`6ac6182d`](https://github.com/govbot-history/ct-legislation-scraper/tree/6ac6182d1172aa789dda4a7d03035341942f5df7), Govbot's raw scrape history, with Govbot's formatter at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) ([SEED.md](SEED.md)) |
| Votes | 2026-12-05: from OpenStates' bulk export (generated 2026-03-14, 864 votes), formatted with Govbot's formatter at [`fb624bd1`](https://github.com/chihacknight/govbot/tree/fb624bd1d4c428c5008dd2ac38f1e21703c7216e) |
| Scraped | never: the scraper repo's three runs failed: [46284998209](https://github.com/govbot-archive/ct-2025-scraper/actions/runs/46284998209) (2026-11-29, ftp.cga.ct.gov timed out from GitHub's runner); [46294138028](https://github.com/govbot-archive/ct-2025-scraper/actions/runs/46294138028) (2026-11-29, the same); [47544197880](https://github.com/govbot-archive/ct-2025-scraper/actions/runs/47544197880) (2026-12-05, on Govbot's home runner (Ida): the FTP site now holds only 2026, so the scraper returned nothing) |
| Moved here | 2026-12-10: this repo from `govbot-data/ct-2025`, the scraper repo from `govbot-openstates-scrapers/ct-2025-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#338](https://github.com/chihacknight/govbot/pull/338)) to add its votes;
  `jurisdictions.py apply` created `govbot-openstates-scrapers/ct-2025-scraper` and `govbot-data/ct-2025`.
- No data repo held this session, so its folder was rebuilt from the raw scrape history (SEED.md): each
  action's `first_seen` is the first scrape that had it. That history starts on 2025-11-27, after the session
  ended, so `first_seen` says when Govbot saw an item, not when it happened: 2025-12-07 to 2026-12-05 here (the
  votes carry their import date, 2026-12-05).
- The pair's own scrape (`bills votes`) failed each time, so the votes came from OpenStates' bulk export
  instead, converted to raw vote files and run through the formatter over this repo.
- The extract-text workflow kept restarting without finishing and was turned off (see Known gaps in README.md).
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
