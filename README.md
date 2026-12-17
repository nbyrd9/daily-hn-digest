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

## Latest snapshot - [`2026-12-17.md`](./digests/2026-12-17.md)

_Captured 2026-12-17 08:14 UTC._

1. **[Tell HN: Canada just passed privacy-destroying Bill C-22, companies are leaving](https://news.ycombinator.com/item?id=50927980)**
   1333 points by `slopinthebag` - [530 comments](https://news.ycombinator.com/item?id=50927980)

2. **[The end of Anna's Archive](https://annas-archive.gl/)**
   2995 points by `jarboot` - [725 comments](https://news.ycombinator.com/item?id=50924202)

3. **[Own Your Phone](https://www.ownyourphone.org/)**
   1097 points by `todsacerdoti` - [291 comments](https://news.ycombinator.com/item?id=50925154)

4. **[Linux privilege escalation on every kernel from v4.20](https://seclists.org/oss-sec/2026/q4/1214)**
   353 points by `MarcScott` - [128 comments](https://news.ycombinator.com/item?id=50928210)

5. **[2027 is prime year](https://community.wolfram.com/t/2027-is-prime-year/28811)**
   19 points by `antononcube` - [3 comments](https://news.ycombinator.com/item?id=50877720)

6. **[Windscribe Is Leaving Canada](https://windscribe.com/blog/windscribe-is-leaving-canada/)**
   370 points by `sdko` - [60 comments](https://news.ycombinator.com/item?id=50926931)

7. **[FreeBSD 15.2](https://www.freebsd.org/releases/15.2R/relnotes/)**
   66 points by `kev009` - [12 comments](https://news.ycombinator.com/item?id=50900902)

8. **[PgBouncer 1.26.2 fixes 10 CVEs, including login with the password 'MD5'](https://www.pgbouncer.org/changelog.html#pgbouncer-126x)**
   162 points by `wondersky` - [28 comments](https://news.ycombinator.com/item?id=50928992)

9. **[Typography of Neon Genesis Evangelion (2019)](https://fontsinuse.com/uses/28760/neon-genesis-evangelion)**
   31 points by `Ariarule` - [0 comments](https://news.ycombinator.com/item?id=50866380)

10. **[Tapping Don't Allow did not stop an app from accessing camera in iOS](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/)**
   432 points by `MrFinch` - [124 comments](https://news.ycombinator.com/item?id=50924548)
