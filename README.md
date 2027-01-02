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

## Latest snapshot - [`2027-01-02.md`](./digests/2027-01-02.md)

_Captured 2027-01-02 03:23 UTC._

1. **[Ask HN: What tools are you using to avoid AI lock in?](https://news.ycombinator.com/item?id=51147014)**
   339 points by `newswangerd` - [317 comments](https://news.ycombinator.com/item?id=51147014)

2. **[2026 in LLMs: The year of tools in a loop](https://simonwillison.net/2027/Jan/1/2026-in-llms/)**
   47 points by `simonw` - [14 comments](https://news.ycombinator.com/item?id=51154827)

3. **[TRELLIS.3](https://microsoft.github.io/TRELLIS.3/)**
   716 points by `lasajar` - [238 comments](https://news.ycombinator.com/item?id=51148915)

4. **[Show HN: OoOpsie – Out-of-order pipeline simulator and interactive explorer](https://ooopsie.dev/)**
   180 points by `mattgodbolt` - [99 comments](https://news.ycombinator.com/item?id=51146566)

5. **[OpenAudible has been discontinued](https://openaudible.org/)**
   48 points by `lousando` - [24 comments](https://news.ycombinator.com/item?id=51154626)

6. **[Vim flaw allows Linux, macOS command execution when opening files](https://github.com/vim/vim/security/advisories/GHSA-f7c2-f595-5frh)**
   140 points by `wondersky` - [36 comments](https://news.ycombinator.com/item?id=51092557)

7. **[The 1931 Joy of Cooking’s ePub is ready for your phone or e-reader](https://blog.archive.org/2027/01/01/the-1931-joy-of-cookings-epub-is-ready-for-your-phone-or-e-reader/)**
   171 points by `ChrisArchitect` - [57 comments](https://news.ycombinator.com/item?id=51151577)

8. **[174 new Polymarket accounts bet 18.6x normal before the Iran strike](https://www.petervijeh.com/projects/iran-strike)**
   109 points by `p-s-v` - [47 comments](https://news.ycombinator.com/item?id=51155182)

9. **[Detecting speech without AI in just 18 KiB of C](https://arxiv.org/abs/2612.49265)**
   162 points by `freelaptops` - [31 comments](https://news.ycombinator.com/item?id=51152038)

10. **[What if the bottleneck is software demand, not supply?](https://codemanship.wordpress.com/2027/01/01/what-if-the-bottleneck-is-software-demand-not-supply/)**
   503 points by `lokicik` - [468 comments](https://news.ycombinator.com/item?id=51147917)
