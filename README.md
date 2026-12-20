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

_Captured 2026-12-20 00:49 UTC._

1. **[Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)**
   295 points by `lukasschwab` - [152 comments](https://news.ycombinator.com/item?id=50971112)

2. **[Tell HN: Opus 5.5 refuses to work on any “biology-adjacent” code](https://news.ycombinator.com/item?id=50968353)**
   1008 points by `f6v` - [348 comments](https://news.ycombinator.com/item?id=50968353)

3. **[What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html)**
   176 points by `mwcampbell` - [28 comments](https://news.ycombinator.com/item?id=50965110)

4. **[Woman experienced 'hibernation-like' state in winter for more than 30 years](https://www.theguardian.com/science/2026/dec/18/woman-hibernation-syndrome-winter)**
   170 points by `thunderbong` - [86 comments](https://news.ycombinator.com/item?id=50961166)

5. **[City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again)**
   141 points by `cookmeplox` - [41 comments](https://news.ycombinator.com/item?id=50955613)

6. **[Notes from atop the A.I. summit](https://idlewords.com/2026/12/notes_from_atop_the_ai_summit.htm)**
   118 points by `jashkenas` - [55 comments](https://news.ycombinator.com/item?id=50951469)

7. **[Mateo Flórez, 90-year-old inventor creating paintings with X-ray and a scalpel](https://en.ara.cat/sunday/mateo-florez-the-ninety-year-old-inventor-who-has-gone-viral-with-an-x-ray-and-scalpel_130_5935510.html)**
   61 points by `embedding-shape` - [3 comments](https://news.ycombinator.com/item?id=50969462)

8. **[FLAME: Modified LAME MP3 encoder](https://github.com/marcoarment/flame)**
   103 points by `josephduffy` - [35 comments](https://news.ycombinator.com/item?id=50945868)

9. **[Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497)**
   1945 points by `fauigerzigerk` - [686 comments](https://news.ycombinator.com/item?id=50965083)

10. **[Brilliant computer chip Diné weaving](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html)**
   128 points by `todsacerdoti` - [19 comments](https://news.ycombinator.com/item?id=50967977)
