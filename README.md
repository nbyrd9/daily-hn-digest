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

## Latest snapshot - [`2027-01-01.md`](./digests/2027-01-01.md)

_Captured 2027-01-01 00:09 UTC._

1. **[River-1-Base: 2.66T-parameter open-weight model](https://river.ai/river-1-base)**
   479 points by `jasondavies` - [114 comments](https://news.ycombinator.com/item?id=51136885)

2. **[Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions)**
   84 points by `EA-3167` - [44 comments](https://news.ycombinator.com/item?id=51139415)

3. **[Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)**
   580 points by `saaaaaam` - [528 comments](https://news.ycombinator.com/item?id=51134890)

4. **[Open Problems in History](https://historyproblems.com/about)**
   48 points by `whythismatters` - [16 comments](https://news.ycombinator.com/item?id=51139625)

5. **[Grok 5](https://spacexsi.com/news/grok-5)**
   575 points by `jdoliner` - [410 comments](https://news.ycombinator.com/item?id=51138528)

6. **[Tattle HN: Opus 5.5 is aggressivly checking licenses](https://news.ycombinator.com/item?id=51139671)**
   123 points by `matt3210` - [78 comments](https://news.ycombinator.com/item?id=51139671)

7. **[Satoshi's miner, the PS3, and a 17-year-old memory leak](https://bitslog.com/2026/12/30/satoshis-miner-the-ps3-and-a-17-year-old-memory-leak/)**
   38 points by `leonidasv` - [0 comments](https://news.ycombinator.com/item?id=51139488)

8. **[Fil-C Forks](https://fil-c.org/forks)**
   45 points by `pizlonator` - [1 comments](https://news.ycombinator.com/item?id=51139180)

9. **[No One Knows What's Coming](https://journal.stuffwithstuff.com/2026/12/31/no-one-knows-whats-coming/)**
   50 points by `ingve` - [27 comments](https://news.ycombinator.com/item?id=51138678)

10. **[ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)**
   1270 points by `ff00rr` - [451 comments](https://news.ycombinator.com/item?id=51133672)
