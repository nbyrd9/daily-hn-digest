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

## Latest snapshot - [`2026-12-22.md`](./digests/2026-12-22.md)

_Captured 2026-12-22 19:13 UTC._

1. **[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)**
   742 points by `notfried` - [143 comments](https://news.ycombinator.com/item?id=51008586)

2. **[Rattle, Anthropic's new language: 70% from open source, under 6% net-new code?](https://www.garygitton.com/notes/rattle-lineage-audit)**
   155 points by `garygitton` - [61 comments](https://news.ycombinator.com/item?id=51010508)

3. **[Cyberattack Forces Japan's Suntory to Halt Alcohol, Food Shipments](https://japannews.yomiuri.co.jp/business/companies/20261211-363556/)**
   54 points by `mushstory` - [12 comments](https://news.ycombinator.com/item?id=51010736)

4. **[Ask HN: Are you going to stop using Claude at work?](https://news.ycombinator.com/item?id=51010756)**
   97 points by `iamdamian` - [48 comments](https://news.ycombinator.com/item?id=51010756)

5. **[Endometriosis: A cancer-like phenomenon](https://www.intechopen.com/chapters/1241764)**
   387 points by `Topfi` - [106 comments](https://news.ycombinator.com/item?id=51006911)

6. **[Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27)**
   1541 points by `hoodied` - [463 comments](https://news.ycombinator.com/item?id=51002442)

7. **[Bosch launches official heat pump APIs for local and remote access](https://developer.bosch-homecomfortgroup.com/)**
   368 points by `n03dic0de3` - [198 comments](https://news.ycombinator.com/item?id=51005157)

8. **[Claude Opus 5.6 requires data retention by default](https://claude.com/changelog/claude-opus-5-6-data-retention)**
   393 points by `borisjabes` - [198 comments](https://news.ycombinator.com/item?id=51009951)

9. **[Linux on Apple Silicon M1-M6](https://aurorasilicon.org/)**
   551 points by `jgoyvaerts` - [428 comments](https://news.ycombinator.com/item?id=51006486)

10. **[Ruby 4.1 is the most memory efficient version of Ruby](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/)**
   141 points by `ksec` - [73 comments](https://news.ycombinator.com/item?id=50975459)
