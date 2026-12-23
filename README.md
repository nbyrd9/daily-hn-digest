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

## Latest snapshot - [`2026-12-23.md`](./digests/2026-12-23.md)

_Captured 2026-12-23 00:37 UTC._

1. **[Starship Caught](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt)**
   916 points by `iamronaldo` - [508 comments](https://news.ycombinator.com/item?id=51012156)

2. **[Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888)**
   392 points by `surprisetalk` - [46 comments](https://news.ycombinator.com/item?id=51008888)

3. **[Mistral Discovery: Frontier AI in the hands of scientists](https://mistral.ai/news/mistral-discovery/)**
   1262 points by `notfried` - [256 comments](https://news.ycombinator.com/item?id=51008586)

4. **[OpenRouter Introduces "Verified ZDR"](https://openrouter.ai/blog/announcements/verified-zdr/)**
   322 points by `Seattle3503` - [136 comments](https://news.ycombinator.com/item?id=51012951)

5. **[I do not consent to be governed by AI corporations](https://humanparadox.org/i-do-not-consent-to-be-governed-by-ai-corporations/)**
   347 points by `colingauvin` - [133 comments](https://news.ycombinator.com/item?id=51011848)

6. **[Mistral launching new Max-Tier: $1.8k in Vibe usage](https://mistral.ai/pricing/)**
   111 points by `perks_12` - [28 comments](https://news.ycombinator.com/item?id=51014479)

7. **[New York governor vetoes threat to the open web](https://www.eff.org/deeplinks/2026/12/victory-ny-gov-hochul-vetoes-threat-open-web)**
   260 points by `hn_acker` - [54 comments](https://news.ycombinator.com/item?id=50998293)

8. **[A woman who mapped the moon](https://www.themarginalian.org/2026/12/20/annabel-olson-usgs/)**
   19 points by `unpredict` - [0 comments](https://news.ycombinator.com/item?id=51016173)

9. **[The Blood programming language](https://github.com/anomalyco/blood)**
   283 points by `closetheloopdev` - [139 comments](https://news.ycombinator.com/item?id=51013015)

10. **[Google got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)**
   209 points by `xnx` - [76 comments](https://news.ycombinator.com/item?id=51012173)
