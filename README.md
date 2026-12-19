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

_Captured 2026-12-19 19:05 UTC._

1. **[Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc)**
   799 points by `grej` - [241 comments](https://news.ycombinator.com/item?id=50966598)

2. **[Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code](https://news.ycombinator.com/item?id=50968353)**
   72 points by `f6v` - [22 comments](https://news.ycombinator.com/item?id=50968353)

3. **[Brilliant Computer Chip Diné Weaving](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html)**
   33 points by `todsacerdoti` - [5 comments](https://news.ycombinator.com/item?id=50967977)

4. **[UWS Woman Still Lives with 2 Turtles She Saved from Soup in 1975](https://www.westsiderag.com/2026/12/07/uws-woman-saved-2-turtles-from-becoming-soup-at-citarella-in-1975-51-years-later-they-still-live-with-her)**
   242 points by `gnabgib` - [127 comments](https://news.ycombinator.com/item?id=50928555)

5. **[Capitalism and Inefficient Consumption](https://drafts.interfluidity.com/2026/12/15/capitalism-and-inefficient-consumption/index.html)**
   25 points by `momentmaker` - [7 comments](https://news.ycombinator.com/item?id=50968231)

6. **[Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497)**
   1102 points by `fauigerzigerk` - [443 comments](https://news.ycombinator.com/item?id=50965083)

7. **[Low Tech Webring Directory](https://emreed.net/LowTech_Directory)**
   56 points by `ohjeez` - [14 comments](https://news.ycombinator.com/item?id=50966622)

8. **[The Wastefulness of Tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/)**
   351 points by `ExMachina73` - [228 comments](https://news.ycombinator.com/item?id=50964784)

9. **[Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809)**
   864 points by `0-day` - [266 comments](https://news.ycombinator.com/item?id=50962809)

10. **[Self-hosting your own media considered harmful according to YouTube (2025)](https://www.jeffgeerling.com/blog/2025/self-hosting-your-own-media-considered-harmful-updated/)**
   161 points by `ohy` - [46 comments](https://news.ycombinator.com/item?id=50966333)
