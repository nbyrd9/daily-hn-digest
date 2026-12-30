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

## Latest snapshot - [`2026-12-30.md`](./digests/2026-12-30.md)

_Captured 2026-12-30 19:03 UTC._

1. **[Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/)**
   439 points by `frabjoused` - [179 comments](https://news.ycombinator.com/item?id=51120999)

2. **[IBM Ends Visa Sponsorship, Gives Workers Until Dec 31 to Relocate or Leave](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline)**
   128 points by `duhast` - [53 comments](https://news.ycombinator.com/item?id=51121758)

3. **[How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/)**
   268 points by `jonathanhuang` - [42 comments](https://news.ycombinator.com/item?id=51120884)

4. **[Embracing USB-C](https://chuck.is/usb-c/)**
   125 points by `speckx` - [50 comments](https://news.ycombinator.com/item?id=51121362)

5. **[Ask HN: Is requiring Full Disk Access for a coding test normal now?](https://news.ycombinator.com/item?id=51090202)**
   940 points by `amarlearning` - [647 comments](https://news.ycombinator.com/item?id=51090202)

6. **[Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md)**
   111 points by `idempotent_` - [40 comments](https://news.ycombinator.com/item?id=51120843)

7. **[Software Isn't Having a Comeback. Cybersecurity Is](https://money.bearblog.dev/software-isnt-having-a-comeback-cybersecurity-is/)**
   37 points by `speckx` - [30 comments](https://news.ycombinator.com/item?id=51121682)

8. **[Show HN: Websites that closed for the holidays for security reasons](https://www.adriankrebs.ch/blog/holiday-shutdowns/)**
   316 points by `hubraumhugo` - [189 comments](https://news.ycombinator.com/item?id=51117176)

9. **[ARMing Java: digging into an obscure hardware JVM](https://fractalfir.github.io/generated_html/jazelle.html)**
   125 points by `mands` - [38 comments](https://news.ycombinator.com/item?id=51076195)

10. **[Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color [video]](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color)**
   139 points by `ryan-c` - [39 comments](https://news.ycombinator.com/item?id=51118740)
