# Seeded from the raw scrape history

`country:us/state:ct/sessions/2025/` (4076 bills, 8149 files) was built on 2026-11-29 from
[`govbot-history/ct-legislation-scraper`](https://github.com/govbot-history/ct-legislation-scraper) at commit
[`6ac6182d1172aa789dda4a7d03035341942f5df7`](https://github.com/govbot-history/ct-legislation-scraper/tree/6ac6182d1172aa789dda4a7d03035341942f5df7) (the last scrape that held this session,
2026-02-05T08:30:50+00:00), with govbot's formatter at
[`c254de996cd164a123d0a7739968c4c5d13cc50a`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a). Its action logs were
rebuilt from that repo's whole history (`backfill_logs.py`), so each action's `first_seen` is the
first scrape that had it; the history starts on 2025-11-27, after the session ended, so the
earliest `first_seen` is the first scrape that held the session.

No data repo held this session, and the raw history has **no votes** (the votes scraper never
ran). Everything after this commit comes from this pair's own scraper (`bills votes`).
