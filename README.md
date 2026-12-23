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

_Captured 2026-12-23 08:45 UTC._

1. **[Starship Caught](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt)**
   1438 points by `iamronaldo` - [754 comments](https://news.ycombinator.com/item?id=51012156)

2. **[UTM 5 brings snapshots and disposable VMs to Apple Virtualization](https://github.com/utmapp/UTM/releases/tag/v5.0.8)**
   156 points by `BOOSTERHIDROGEN` - [9 comments](https://news.ycombinator.com/item?id=51018472)

3. **[Tell HN: Upvote interesting stories on /newest](https://news.ycombinator.com/item?id=51008888)**
   782 points by `surprisetalk` - [86 comments](https://news.ycombinator.com/item?id=51008888)

4. **[Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)**
   45 points by `ma2kx` - [4 comments](https://news.ycombinator.com/item?id=51019176)

5. **[Microsoft's 1.4B Buildings](https://tech.marksblogg.com/ms-buildings-2026-11.html)**
   16 points by `marklit` - [3 comments](https://news.ycombinator.com/item?id=51019777)

6. **[Baldur's Gate II](https://www.filfre.net/2026/12/baldurs-gate-ii/)**
   25 points by `doppp` - [8 comments](https://news.ycombinator.com/item?id=51019482)

7. **[Independent Assessment of Anthropic’s Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)**
   101 points by `myhandleisbest` - [66 comments](https://news.ycombinator.com/item?id=51019266)

8. **[Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/)**
   467 points by `Seattle3503` - [211 comments](https://news.ycombinator.com/item?id=51012951)

9. **[Cloudflare's Responsible AI page stops saying they don't train LLMs on your data](https://news.ycombinator.com/item?id=51016411)**
   472 points by `brushfoot` - [52 comments](https://news.ycombinator.com/item?id=51016411)

10. **[The bitter lesson is still upon us](https://plicara.ai/essays/bitter-lesson-still-upon-us/)**
   142 points by `gmays` - [72 comments](https://news.ycombinator.com/item?id=51017768)
