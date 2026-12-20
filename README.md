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

## Latest snapshot - [`2026-12-20.md`](./digests/2026-12-20.md)

_Captured 2026-12-20 07:57 UTC._

1. **[Cheapest/Fastest Uncensored DeepSeek v4.1 1214 Flash – 812 token/s](https://compute.cheap/models/deepseek-v4-1-flash)**
   304 points by `ethicsNotFound` - [124 comments](https://news.ycombinator.com/item?id=50972876)

2. **[Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353)**
   1377 points by `f6v` - [436 comments](https://news.ycombinator.com/item?id=50968353)

3. **[The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture)**
   223 points by `aghuang` - [181 comments](https://news.ycombinator.com/item?id=50972208)

4. **[The reconstructed Simula 1986 standard is now available](https://news.ycombinator.com/item?id=50929628)**
   12 points by `Rochus` - [0 comments](https://news.ycombinator.com/item?id=50929628)

5. **[Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)**
   704 points by `lukasschwab` - [327 comments](https://news.ycombinator.com/item?id=50971112)

6. **[What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html)**
   331 points by `mwcampbell` - [40 comments](https://news.ycombinator.com/item?id=50965110)

7. **[AMD's Venice SoC: Navigating the Data Canals](https://chipsandcheese.com/p/amds-venice-soc-navigating-the-data)**
   45 points by `zdw` - [7 comments](https://news.ycombinator.com/item?id=50973175)

8. **[Woman experienced 'hibernation-like' state in winter for more than 30 years](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter)**
   305 points by `thunderbong` - [152 comments](https://news.ycombinator.com/item?id=50961166)

9. **[City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again)**
   256 points by `cookmeplox` - [83 comments](https://news.ycombinator.com/item?id=50955613)

10. **[Notes from atop the A.I. summit](https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm)**
   256 points by `jashkenas` - [149 comments](https://news.ycombinator.com/item?id=50951469)
