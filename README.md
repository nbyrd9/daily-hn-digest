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

## Latest snapshot - [`2026-12-10.md`](./digests/2026-12-10.md)

_Captured 2026-12-10 05:49 UTC._

1. **[Meta's Universal Brain Model: one encoder for five brain devices, 113k hours](https://github.com/facebookresearch/universal-brain)**
   132 points by `wondersky` - [60 comments](https://news.ycombinator.com/item?id=50832741)

2. **[The internet needs new locks. Don't let NSA pick them](https://soghoian.net/blog/internet-needs-new-locks/)**
   907 points by `charlieok` - [355 comments](https://news.ycombinator.com/item?id=50826306)

3. **[Fortinet confirms FortiManager auth bypass exploited in the wild (CVSS 9.6)](https://www.fortiguard.com/psirt/FG-IR-26-290)**
   117 points by `wondersky` - [24 comments](https://news.ycombinator.com/item?id=50831882)

4. **[Olo – A whole desktop for Linux, in the spirit of BeOS](https://olo-desktop.com/)**
   322 points by `akka47` - [161 comments](https://news.ycombinator.com/item?id=50829167)

5. **[Run iOS 27 as an App on Android](https://github.com/tiann/iDroid)**
   15 points by `jeswin` - [0 comments](https://news.ycombinator.com/item?id=50833569)

6. **[Surviving the RAMpocalypse: swap, zram and zswap on Linux](https://blog.bosscher.ch/posts/linux_memory_hierarchy/)**
   46 points by `LaurensBER` - [11 comments](https://news.ycombinator.com/item?id=50807851)

7. **[Cisco Secure Email Gateway: unauthenticated root RCE under active exploitation](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)**
   131 points by `wondersky` - [61 comments](https://news.ycombinator.com/item?id=50831338)

8. **[Toaster – turns whatever's playing into live Strudel code](https://toaster.locust.lol)**
   22 points by `Aryon111` - [3 comments](https://news.ycombinator.com/item?id=50804005)

9. **[US draft law that could restrict publication of open weights AI models [pdf]](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)**
   96 points by `freakynit` - [30 comments](https://news.ycombinator.com/item?id=50833479)

10. **[Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1)**
   4 points by `aaronw122` - [0 comments](https://news.ycombinator.com/item?id=50833907)
