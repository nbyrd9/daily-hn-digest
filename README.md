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

_Captured 2026-12-19 13:45 UTC._

1. **[Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809)**
   470 points by `0-day` - [110 comments](https://news.ycombinator.com/item?id=50962809)

2. **[What Happened to 3dfx](https://dfarq.homeip.net/why-3dfx-failed-in-the-year-2000/)**
   80 points by `ibobev` - [40 comments](https://news.ycombinator.com/item?id=50920154)

3. **[Anna's Archive Torrent Swarm Triage](https://project-elyx.github.io/ATor/)**
   1275 points by `rendx` - [344 comments](https://news.ycombinator.com/item?id=50955002)

4. **[Muse Glimmer 1.5](https://dev.meta.ai/models/muse-glimmer)**
   620 points by `giancarlostoro` - [182 comments](https://news.ycombinator.com/item?id=50957517)

5. **[Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook](https://weirdware.io/aurora/cyberpunk-performance.html)**
   313 points by `cwaffles` - [173 comments](https://news.ycombinator.com/item?id=50960211)

6. **[The Wastefulness of Tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/)**
   4 points by `ExMachina73` - [0 comments](https://news.ycombinator.com/item?id=50964784)

7. **[The Missing IBM Slides](https://mylesmarino.com/posts/ibm)**
   105 points by `tjwds` - [8 comments](https://news.ycombinator.com/item?id=50919853)

8. **[PureDarwin 2026.12: A Fresh Start](https://puredarwin.org/news/PureDarwin-2026-12-A-Fresh-Start.html)**
   58 points by `nateb2022` - [9 comments](https://news.ycombinator.com/item?id=50915267)

9. **[GTA VI Now Playable at 30 FPS on Linux](https://portwatch-vi.xyz/)**
   538 points by `notfried` - [454 comments](https://news.ycombinator.com/item?id=50957790)

10. **[Gitlab.com now supports post-quantum SSH keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/)**
   157 points by `kuahyeow` - [18 comments](https://news.ycombinator.com/item?id=50961089)
