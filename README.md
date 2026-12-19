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

## Latest snapshot - [`2026-12-19.md`](./digests/2026-12-19.md)

_Captured 2026-12-19 08:08 UTC._

1. **[42% of websites that accepted "Reject all" still loaded trackers](https://opendingo.com/research/2026-11-popular-websites)**
   169 points by `ravipatib` - [80 comments](https://news.ycombinator.com/item?id=50961743)

2. **[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)**
   470 points by `surprisetalk` - [469 comments](https://news.ycombinator.com/item?id=50960304)

3. **[Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/)**
   1073 points by `rendx` - [304 comments](https://news.ycombinator.com/item?id=50955002)

4. **[Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer)**
   497 points by `giancarlostoro` - [155 comments](https://news.ycombinator.com/item?id=50957517)

5. **[Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook](https://weirdware.io/aurora/cyberpunk-performance.html)**
   192 points by `cwaffles` - [98 comments](https://news.ycombinator.com/item?id=50960211)

6. **[Ask HN: How can one help improve open models?](https://news.ycombinator.com/item?id=50960937)**
   189 points by `qwertyforce` - [55 comments](https://news.ycombinator.com/item?id=50960937)

7. **[Redis confirms GitHub breach: Hijacked accounts hit signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key)**
   254 points by `MadrasThorn` - [99 comments](https://news.ycombinator.com/item?id=50957204)

8. **[New versions of CockroachDB are going to be closed source](https://www.cockroachlabs.com/blog/source-code-protection/)**
   332 points by `aghuang` - [201 comments](https://news.ycombinator.com/item?id=50957123)

9. **[Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp)**
   289 points by `V3sr` - [86 comments](https://news.ycombinator.com/item?id=50956530)

10. **[Gitlab.com now supports post-quantum SSH keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/)**
   47 points by `kuahyeow` - [3 comments](https://news.ycombinator.com/item?id=50961089)
