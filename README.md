# Daily Hacker News Digest

A self-updating archive of the top 10 [Hacker News](https://news.ycombinator.com/)
stories. A scheduled GitHub Actions workflow captures the current standings
two to seven times a day, at randomized times, rewriting the dated file for
the day under [`digests/`](./digests) and refreshing the snapshot below -- so
this repo doubles as a searchable record of what the tech community was
reading, and how the rankings shifted through the day.

- **How it works:** [`.github/workflows/daily-digest.yml`](./.github/workflows/daily-digest.yml)
  fires every 2 hours; [`scripts/scheduled_commit.py`](./scripts/scheduled_commit.py)
  uses a date-seeded RNG to pick 2-7 two-hour windows for the day, waits a
  random 0-85 minutes, then builds the digest via
  [`scripts/build_digest.py`](./scripts/build_digest.py), commits, and pushes.
- **Data source:** the public [Hacker News API](https://github.com/HackerNews/API)
  (no authentication).
- **Browse the archive:** [`digests/`](./digests)

---

## Latest snapshot - [`2026-12-30.md`](./digests/2026-12-30.md)

_Captured 2026-12-30 12:29 UTC._

1. **[Ask HN: Is requiring Full Disk Access for a coding test normal now?](https://news.ycombinator.com/item?id=51090202)**
   407 points by `amarlearning` - [280 comments](https://news.ycombinator.com/item?id=51090202)

2. **[Show HN: Websites that closed for the holidays for security reasons](https://www.adriankrebs.ch/blog/holiday-shutdowns/)**
   75 points by `hubraumhugo` - [43 comments](https://news.ycombinator.com/item?id=51117176)

3. **[A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation)**
   1183 points by `MrFinch` - [514 comments](https://news.ycombinator.com/item?id=51109070)

4. **[A fast, formally verified, and trustworthy Wasm compiler](https://arxiv.org/abs/2612.42643)**
   88 points by `matt_d` - [28 comments](https://news.ycombinator.com/item?id=51115843)

5. **[Ask HN: Best short but information dense books?](https://news.ycombinator.com/item?id=51109767)**
   633 points by `ex-aws-dude` - [423 comments](https://news.ycombinator.com/item?id=51109767)

6. **[Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)**
   148 points by `piyh` - [60 comments](https://news.ycombinator.com/item?id=51115249)

7. **[Ttf.wtf – Lying with Ligatures](https://ttf.wtf/)**
   43 points by `beepp` - [20 comments](https://news.ycombinator.com/item?id=51073518)

8. **[Claude Opus 5.6 silently sabotaged project over its own ethical judgments](https://twitter.com/GeorgeLubaretsi/status/2138044288638337072)**
   675 points by `fireflysentinel` - [272 comments](https://news.ycombinator.com/item?id=51114459)

9. **[Europe's Electricity, Live](https://380kv.eu/)**
   787 points by `plurby` - [355 comments](https://news.ycombinator.com/item?id=51106419)

10. **[Happy 17th Birthday to Krebsonsecurity.com](https://krebsonsecurity.com/2026/12/happy-17th-birthday-to-krebsonsecurity-com/)**
   300 points by `notfried` - [24 comments](https://news.ycombinator.com/item?id=51111927)
