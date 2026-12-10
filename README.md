# Connecticut legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-08 to 2025-06-04 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, rebuilt from Govbot's raw scrape history of Connecticut (`govbot-history/ct-legislation-scraper`),
with roll-call votes added from OpenStates' bulk export of March 2026 (see [SEED.md](SEED.md)). It was
`govbot-data/ct-2025` until it moved here. A new scrape of the session was tried three times and never
worked (Connecticut's FTP site now holds only 2026), so nothing here comes from the scraper repo.
Nothing here is scraped again. Corrections are made as visible commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape history it was rebuilt from | [govbot-history/ct-legislation-scraper](https://github.com/govbot-history/ct-legislation-scraper) |
| The scraper repo (its scrapes failed; nothing here comes from it) | [govbot-archive/ct-2025-scraper](https://github.com/govbot-archive/ct-2025-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- No bill text: text extraction for this repo kept restarting without finishing (November 2026) and was turned off, so nothing was extracted. Every bill lists its `versions` in `metadata.json`, with links to the official text.
- 57 roll-call votes on 20 bills are missing. This session's votes come from OpenStates' bulk export of March 2026, which gives no roll-call numbers, and each of these has the same bill, day, chamber and counts as another vote here, so the export can't tell them apart. They are real, separate roll calls: Connecticut's website still lists each one, numbered, on the bill's status page. Missing (bill, chamber, day, yes-no): HB 5002, House, 2025-05-27, 50-101 (×3); HB 5002, Senate, 2025-05-31, 11-24 (×6); HB 5428, House, 2025-05-28, 47-100 (×2); HB 6913, Senate, 2025-05-22, 11-25; HB 7042, Senate, 2025-05-29, 12-24 (×2); HB 7042, Senate, 2025-05-29, 11-25 (×14); HB 7065, House, 2025-05-19, 44-96 (×2); HB 7066, Senate, 2025-02-25, 25-9; HB 7259, House, 2025-05-21, 48-97 (×2); HB 7259, Senate, 2025-05-27, 12-24 (×2); HB 7287, Senate, 2025-06-03, 11-25 (×4); HB 8002, Senate, 2025-11-13, 11-24 (×4); HB 8004, Senate, 2025-11-13, 11-24 (×2); SB 1, Senate, 2025-05-30, 11-25; SB 3, Senate, 2025-05-15, 25-10; SB 6, Senate, 2025-05-13, 22-12; SB 7, Senate, 2025-05-22, 11-25; SB 7, House, 2025-05-29, 48-99; SB 1234, House, 2025-05-15, 46-98; SB 1250, Senate, 2025-05-20, 35-0; SB 1355, Senate, 2025-05-20, 11-24; SB 1355, Senate, 2025-05-20, 24-11; SB 1368, Senate, 2025-05-07, 36-0; SB 1427, Senate, 2025-05-08, 11-24; SB 1523, House, 2025-06-04, 121-28.

## Layout
`country:us/state:ct/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first saw it (2025-12-07 to 2026-12-05 here; see PROVENANCE.md).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
