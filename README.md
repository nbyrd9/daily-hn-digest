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

## Latest snapshot - [`2026-12-27.md`](./digests/2026-12-27.md)

_Captured 2026-12-27 09:10 UTC._

1. **[Dav1d 1.6.0 Concorde](https://jbkempf.com/blog/2026/dav1d-1.6.0/)**
   76 points by `ksec` - [8 comments](https://news.ycombinator.com/item?id=51071146)

2. **[Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)**
   1012 points by `ksec` - [399 comments](https://news.ycombinator.com/item?id=51062875)

3. **[Filling arbitrary shapes with non-overlapping procedural floral patterns](https://www.media.mit.edu/projects/non-overlapping-floral-patterns/overview/)**
   267 points by `ndr` - [13 comments](https://news.ycombinator.com/item?id=51065904)

4. **[Meta-review identifies what works and what doesn't, to reduce crime and violence](https://bsos.umd.edu/featured-content/largest-ever-meta-review-identifies-what-works-and-what-doesnt-reduce-crime-and)**
   86 points by `gmays` - [95 comments](https://news.ycombinator.com/item?id=51070087)

5. **[Stryker – What is mutation testing?](https://stryker-mutator.io/docs/)**
   36 points by `doodlesdev` - [13 comments](https://news.ycombinator.com/item?id=51071138)

6. **[You Can't Force People to Fix Things: An Interview with Colin Percival](https://www.saasmag.com/you-cant-force-people-to-fix-things-colin-percival-tarsnap/)**
   33 points by `luu` - [9 comments](https://news.ycombinator.com/item?id=51035138)

7. **[Revisiting Windows NT circa April 1991](https://www.pcjs.org/blog/2026/12/21/)**
   52 points by `wewewedxfgdf` - [4 comments](https://news.ycombinator.com/item?id=51033495)

8. **[Dither is a programming language for creative coding](https://dither-lang.netlify.app/)**
   75 points by `droidjj` - [11 comments](https://news.ycombinator.com/item?id=51070142)

9. **[Intel GPU D270: Software Ready for Evolving AI Models](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html)**
   37 points by `peter_d_sherman` - [13 comments](https://news.ycombinator.com/item?id=51070459)

10. **[WorldFlow – Large-scale Text-to-Video Generation in Representation Space](https://tianxingwu.github.io/pages/WorldFlow/)**
   55 points by `JDDunn9` - [4 comments](https://news.ycombinator.com/item?id=51070392)
