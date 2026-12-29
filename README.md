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

## Latest snapshot - [`2026-12-29.md`](./digests/2026-12-29.md)

_Captured 2026-12-29 22:22 UTC._

1. **[A 26-year-old glibc bug that gives you root without a password](https://wakefield.co/research/glibc-local-privilege-escalation)**
   364 points by `MrFinch` - [100 comments](https://news.ycombinator.com/item?id=51109070)

2. **[Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)**
   1395 points by `acossta` - [724 comments](https://news.ycombinator.com/item?id=51104011)

3. **[Ask HN: Best short but information dense books?](https://news.ycombinator.com/item?id=51109767)**
   83 points by `ex-aws-dude` - [63 comments](https://news.ycombinator.com/item?id=51109767)

4. **[Europe's Electricity, Live](https://380kv.eu/)**
   474 points by `plurby` - [198 comments](https://news.ycombinator.com/item?id=51106419)

5. **[ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9)**
   80 points by `agusnicco` - [11 comments](https://news.ycombinator.com/item?id=51109304)

6. **[We have forgotten that privacy is a means, not a goal [video]](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal)**
   95 points by `layer8` - [32 comments](https://news.ycombinator.com/item?id=51108394)

7. **[Japan engineer behind QR code drew inspiration from Go board games with father](https://mainichi.jp/english/articles/20261228/p2a/00m/0na/011000c)**
   45 points by `giuliomagnifico` - [2 comments](https://news.ycombinator.com/item?id=51106581)

8. **[EWM – Emacs Wayland Manager](https://codeberg.org/ezemtsov/ewm)**
   52 points by `long____cat` - [0 comments](https://news.ycombinator.com/item?id=51099258)

9. **[Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s](https://github.com/simeronAI/marlin)**
   391 points by `CostasSarantino` - [106 comments](https://news.ycombinator.com/item?id=51105330)

10. **[Small, quirky, needy: building language models from scratch [video]](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch)**
   211 points by `freelaptops` - [23 comments](https://news.ycombinator.com/item?id=51106023)
