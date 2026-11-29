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

## Latest snapshot - [`2026-11-29.md`](./digests/2026-11-29.md)

_Captured 2026-11-29 05:07 UTC._

1. **[Attention Kmart shoppers – music played over the store PA](https://www.attentionshoppers.net/)**
   106 points by `ChrisArchitect` - [22 comments](https://news.ycombinator.com/item?id=50684400)

2. **[Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks)**
   1246 points by `DeepLogin` - [465 comments](https://news.ycombinator.com/item?id=50676723)

3. **[PocketBase has moved off GitHub](https://github.com/pocketbase/pocketbase/issues/7872)**
   256 points by `p2detar` - [107 comments](https://news.ycombinator.com/item?id=50682659)

4. **[Optimizing Rustc's next trait solver](https://donsz.nl/blog/optimizing-rustcs-next-trait-solver)**
   39 points by `g0xA52A2A` - [0 comments](https://news.ycombinator.com/item?id=50641990)

5. **[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/)**
   371 points by `eiiot` - [117 comments](https://news.ycombinator.com/item?id=50681616)

6. **[The importance of understanding what the fuck is going on](https://blog.jsbarretto.com/post/understanding)**
   231 points by `notfried` - [142 comments](https://news.ycombinator.com/item?id=50682381)

7. **[Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing)**
   341 points by `tombakerbuilds` - [204 comments](https://news.ycombinator.com/item?id=50681509)

8. **[Elephant in the Server Room: >50% of WordPress Sites Run PHP That's EOL by Jan](https://adamgreenough.net/blog/wordpress-php-versions/)**
   25 points by `xadz` - [5 comments](https://news.ycombinator.com/item?id=50683972)

9. **[Lua as a Query Language](https://remy.wang/blog/lua-ql.html)**
   50 points by `remywang` - [14 comments](https://news.ycombinator.com/item?id=50683565)

10. **[Computer Disease (2020)](https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/)**
   224 points by `jvanderbot` - [85 comments](https://news.ycombinator.com/item?id=50679708)
