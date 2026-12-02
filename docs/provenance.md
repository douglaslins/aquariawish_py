# Provenance and credits

This page records where the program's procedures, constants, data and research come from, which tools were used to write the code, and what is not known. It was written on 2026-12-02 from the author's conversation logs and from a check of the referenced repositories on that date. Anything the logs do not show is marked "not recorded". It was drafted with Claude Sonnet 5.5.

Licenses and notices for what ships with the program are in [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md). This page covers the rest: work that shaped the program without being included in it.

## Projects whose procedures and constants were re-implemented

The program does not import, bundle or translate code from the two projects below. The Python code was written after reading their source code, to follow the same procedures and use the same constants. HOYO_GACHA_COUNTER is written in PowerShell, so no line of it could be copied into Python. Both are MIT licensed; their license texts are in the notices file.

### HOYO_GACHA_COUNTER

[github.com/Phunyawee/HOYO_GACHA_COUNTER](https://github.com/Phunyawee/HOYO_GACHA_COUNTER). MIT, Copyright (c) 2025 Phunyawee. Read at commit `ae6cce2` (2026-06-25). The author's research file named it as one of two reference trackers.

| Taken from it | Where here |
|---|---|
| Finding the history link: the game folder from the game's log file, the newest `data_2` file under `webCaches`, the web address that holds an `authkey` | `pt/locate.py`: `data_dir_from_log`, `cache_files`, `candidate_links` |
| The history request: 20 items a page, paging with `end_id`, 0.6 s between pages, 10 s timeout, a 15 s wait and up to 5 retries when the answer says "frequently" | `pt/client.py`: `PAGE_SIZE`, `PAUSE`, `PAGE_TIMEOUT`, `RATE_WAIT`, `RATE_RETRIES`, `Client.pages` |
| Per game: the `game_biz` value, the API path, the banner codes and the top-rarity value (ZZZ calls its S-Rank 4) | `pt/games.py`: `GENSHIN`, `HSR`, `ZZZ` |
| Hard-pity caps by banner code: 80 for weapon, Light Cone, W-Engine and Bangboo, 90 for the others | `pt/games.py`: `Group.hard` |
| Pity counting: oldest pull first, a counter reset at each 5-star, Genshin banner codes 301 and 400 as one counter | `pt/engine.py`: `derive` |
| Luck grade: SS, A, B, C and F with cutoffs 50, 60, 73 and 76 on the average pity | `pt/settings.py`: `DEFAULTS["grade"]`; `pt/engine.py`: `grade` |
| The default Star Rail loss pool (the first seven names of its list, in its order) and the default Genshin standard 5-star list (the same seven names, in another order) | `pt/settings.py`: `DEFAULTS["lossPool"]`; `pt/games.py`: `STANDARD_5` |
| The cost of one pull, 160 | `pt/games.py`: `Game.pull_cost` |

Where this program differs from it, as checked on 2026-12-02:

- The cache file is read as bytes. The whole web address is kept, where HOYO_GACHA_COUNTER cuts it at `game_biz`. The key is not decoded and encoded again; HOYO_GACHA_COUNTER parses the query and builds it again. An address is used only when its host belongs to the game's company; HOYO_GACHA_COUNTER has no such check. (`pt/locate.py`)
- The host lists are only partly the same: the Genshin and Zenless Zone Zero hosts match its hosts, and the Star Rail host is `public-operation-hkrpg-sg.hoyoverse.com` here and `public-operation-hkrpg.hoyoverse.com` there. This program also lists the `mihoyo.com` hosts.
- For Star Rail character banners the loss pool is a setting. HOYO_GACHA_COUNTER uses a fixed list. The Zenless Zone Zero standard list here has five names and differs from its list of six.

HOYO_GACHA_COUNTER names its own sources in [REFERENCES.md](https://github.com/Phunyawee/HOYO_GACHA_COUNTER/blob/main/REFERENCES.md): paimon.moe, Star Rail Station and ZZZ RNG.moe for data and logic, and UIGF for the export format.

### genshin.py

[github.com/thesadru/genshin.py](https://github.com/thesadru/genshin.py). MIT, Copyright (c) 2021 sadru. Read at commit `2d20ab1` (2026-10-21). The program does not import it or use its code. It shares facts with it:

| Fact | In genshin.py | Where here |
|---|---|---|
| The error codes -100 and -101 (the key) and -110 ("too frequently") | `genshin/errors.py` | `pt/client.py`: `interpret` |
| The response field `region_time_zone`, read first for the time offset | `genshin/client/components/gacha.py` | `pt/sync.py` |
| The game log file locations | `genshin/utility/logfile.py` | `pt/locate.py`: `LOG_FILES` |
| The UID prefix digits of each server | `genshin/utility/uid.py` | `pt/games.py`: `_REGIONS` |

genshin.py also has a table of server UTC offsets (`SERVER_TIMEZONES` in `genshin/constants.py`) with the same values as this program's (America -5, Europe +1, Asia, Taiwan, Hong Kong, Macao and China +8). Whether this program's table was taken from it or from the games' published server time zones is not recorded. The region labels for Zenless Zone Zero prefixes 13 and 17 differ from genshin.py's server names. Where the numbers -100, -101 and -110 entered this program is not recorded.

## Other work that shaped the program

| Source | Holder and license, as found | What it contributed |
|---|---|---|
| [paimon.moe](https://github.com/MadeBaruna/paimon-moe) | Made Baruna, MIT | Read for research. Shared with the program: two Genshin banner names and two host names. |
| [hoyolab-rss-feeds](https://github.com/c3kay/hoyolab-rss-feeds) | c3kay, MIT | Read for research. Shared: the game name `Zenless Zone Zero`. |
| [event-horizon](https://github.com/Pongki69/event-horizon) | Pongki69; no `LICENSE` file, the README says MIT | Read for research. Shared: game and banner names and one message string. The license is not confirmed by the owner. |
| [hakushin-py](https://github.com/seriaati/hakushin-py), [enka-py](https://github.com/seriaati/enka-py) | seriaati, GPL-3.0 | Read for research. Shared: host names and path fragments in `banner_tracker_test.py`. No code was copied. |
| [hoyoverse-api](https://github.com/torikushiii/hoyoverse-api) | torikushiii, AGPL-3.0 | Read for research. The program calls `api.ennead.cc` for the banner calendar, one request per game, using this project's routes (`/mihoyo/<game>/calendar`). The project does not name that host, and who runs it is not recorded. The project's README describes a per-IP rate limit. |
| [genshin-db](https://github.com/theBowja/genshin-db) | theBowja, MIT | Genshin character titles, fetched at run time. |
| [UIGF](https://uigf.org) v4.0 | The UIGF project; license not checked | The export format written by `pt/pulls.py`. Checked against the archived standard page; the official validator was not run. |
| Prydwen (prydwen.gg), a fan site | Terms of service at prydwen.gg/terms | The list of permanent 5-star Star Rail Light Cones in `STANDARD_5["hsr_lightcone"]`, taken in November 2026 and not checked on a live account. Zenless Zone Zero character art is requested from its CDN, one file per featured agent. See the notices file for its terms. |
| [nwn2-ee-save-editor](https://github.com/Micromanner/nwn2-ee-save-editor) | Micromanner, MIT | The layout of the Screenshots section of this README (a hero image and a two-column table with captions). Layout only. |

Libraries, fonts and icons are in THIRD_PARTY_NOTICES.md.

## How this was made

| Who or what | Role, as recorded |
|---|---|
| The author | Project decisions, publishing, and the UI/UX and logo banner, which the README states were designed by hand. |
| Research files | Supplied by the author: `HoYoverse_Gacha_System_Research_v2.md` (titled "v2, corrected", dated 2026-10-21), which names paimon.moe and HOYO_GACHA_COUNTER as its reference trackers, and `HoYoverse_Gacha_System_Research.md`, a compiled document that says it merges two earlier drafts. Who wrote them, and in which conversation, is not recorded. |
| Kimi | Wrote a research document on miHoYo pull tracking in a conversation titled "Gacha Pull Planner" (its session report is filed under 2026-10-21; the conversation date is not recorded). How much of it reached this program, and whether it is one of the drafts that the compiled file merges, is not recorded. |
| Claude (Anthropic) | Checked the research file's claims against current sources on 2026-10-21 and 22 and applied corrections (the corrected file no longer exists, so what changed is not recorded). Read the reference projects above, wrote the program's code, tests and documentation, and audited them, in sessions that start on 2026-10-21. The README states Claude Sonnet 5.5. The model version of each session is not recorded. |

The commit history of this repository starts on 2026-11-12. The history was re-created at least twice (on 2026-11-10 and on 2026-11-12), so the earlier states are not in it.

Items in the code marked `[U]` are not confirmed on a live account. Account sync has only run against a simulated service ([docs/account-sync.md](account-sync.md)).

## Checks made on 2026-12-02

- **Line comparison.** The program's source (53 files: `pt/`, `tests/`, the two top-level scripts and `pulls_tracker_ui/`, without the generated `banners.js`, the licenses and the fonts) was compared with the text files of nine repositories (the two above, plus paimon.moe, hoyolab-rss-feeds, event-horizon, hakushin-py, enka-py, hoyoverse-api and genshin-db). Of 8,724 lines of 28 or more characters, 3 matched: two standard boilerplate lines (`from __future__ import annotations`, the HTML viewport tag) and `from datetime import datetime`. An earlier comparison, made on 2026-11-15 on an earlier tree, also found only boilerplate. A line comparison cannot detect a re-implementation, which is why the procedures and constants are listed above.
- **Rows above.** The HOYO_GACHA_COUNTER rows were checked against its files at `ae6cce2`: the per-game configuration, the log and cache lookup, the history request and paging, the pity counting and caps, the luck grade, the lists and the cost. The genshin.py rows were checked against its files at `2d20ab1`.

## Release history

- **2026-11-10, tag `3335db7`.** The first release. A later inspection of its zip found: no license or notices file; the font file `genshin.woff2` (the project's own note called it a commercial typeface used in the game that must not be redistributed) and four D-DIN font files (whose license terms were not established); `data/selfcheck.txt`, which listed a folder on the build computer; the OpenSSL and WebView2 libraries without their license texts; and build-tool modules that the program does not use.
- **2026-11-12, tag `31180a4`.** The current release. It adds the license and notices files and no longer contains those font files. The notices file inside its zip is older than the one in the repository. As of 2026-11-25 it was the only tag and release in this repository. Whether anyone downloaded the earlier release is not known.

## Not recorded

- Who wrote the two research files and how they relate to Kimi's document, and what the corrections of 2026-10-21 and 22 changed.
- The model version of each Claude session.
- The origin of the first version of `banner_tracker_test.py`, which was written before the surviving record.
- Where the retcode numbers -100, -101 and -110 and the table of UTC offsets and Zenless Zone Zero UID labels in `pt/games.py` came from.
- The operator of `api.ennead.cc`.
