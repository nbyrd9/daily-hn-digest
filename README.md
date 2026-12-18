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

## Latest snapshot - [`2026-12-18.md`](./digests/2026-12-18.md)

_Captured 2026-12-18 08:20 UTC._

1. **[The Hacker News community in your city](https://meet.hn)**
   260 points by `so-cal-schemer` - [65 comments](https://news.ycombinator.com/item?id=50947153)

2. **[NoModem – LTE on a $5 ESP32-S3: no modem chip, no SIM card](https://github.com/jonathanmuller/NoModem)**
   118 points by `goodburb` - [23 comments](https://news.ycombinator.com/item?id=50947421)

3. **[Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/)**
   1294 points by `terramex` - [330 comments](https://news.ycombinator.com/item?id=50940325)

4. **[Open-source ~30 MB Go alternative to OpenAI Skydive](https://github.com/web-casa/divemakeup)**
   65 points by `bigwhite` - [30 comments](https://news.ycombinator.com/item?id=50947359)

5. **[Bill C-22's passage is a generational mistake](https://openmedia.org/press/item/bill-c-22s-passage-is-a-generational-mistake)**
   1466 points by `laurex` - [402 comments](https://news.ycombinator.com/item?id=50936183)

6. **[Gmail "Send as" for third-party accounts is staying](https://support.google.com/mail/answer/17101213?hl=en)**
   265 points by `nreece` - [115 comments](https://news.ycombinator.com/item?id=50931799)

7. **[Internet Friends](https://xkcd.com/3338/)**
   2643 points by `bergie` - [544 comments](https://news.ycombinator.com/item?id=50924121)

8. **[Goodbye Electron: Native desktop and web on Rune](https://opencode.ai/changelog/v2.6.0)**
   907 points by `wondersky` - [528 comments](https://news.ycombinator.com/item?id=50936753)

9. **[Keycloak authentication bypass/account takeover vulnerability](https://nvd.nist.gov/vuln/detail/cve-2026-127227)**
   357 points by `mahmoudimus` - [104 comments](https://news.ycombinator.com/item?id=50942394)

10. **[Formally Verifying Signal's Security at the Machine-Code Level](https://arxiv.org/abs/2612.26424)**
   72 points by `matt_d` - [19 comments](https://news.ycombinator.com/item?id=50946331)
