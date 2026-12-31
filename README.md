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

## Latest snapshot - [`2026-12-31.md`](./digests/2026-12-31.md)

_Captured 2026-12-31 09:33 UTC._

1. **[Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions)**
   580 points by `jacobedawson` - [358 comments](https://news.ycombinator.com/item?id=51125724)

2. **[Ladybird is now available for Windows](https://ladybird.org/posts/windows-alpha/)**
   1138 points by `frabjoused` - [526 comments](https://news.ycombinator.com/item?id=51120999)

3. **[WhatsApp's metadata collection undermines end-to-end encryption](https://symbolic.software/blog/2026-12-30-whatsapp/)**
   175 points by `rzk` - [50 comments](https://news.ycombinator.com/item?id=51129195)

4. **[Computer, Please](https://computerplease.dev/)**
   201 points by `handfuloflight` - [61 comments](https://news.ycombinator.com/item?id=51127216)

5. **[California outlaws free AI tools that won't tag your pictures](https://reclaimthenet.org/california-outlaws-ai-tools-without-image-tagging)**
   56 points by `Brajeshwar` - [18 comments](https://news.ycombinator.com/item?id=51129875)

6. **[Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md)**
   562 points by `idempotent_` - [165 comments](https://news.ycombinator.com/item?id=51120843)

7. **[Down the USB-C rabbit hole](https://chuck.is/usb-c/)**
   430 points by `speckx` - [245 comments](https://news.ycombinator.com/item?id=51121362)

8. **[Why I love Julia](https://blog.ofdisorder.de/blogs/006.html)**
   166 points by `ndr` - [72 comments](https://news.ycombinator.com/item?id=51116563)

9. **[Card skimmer hiding inside an icon as an invisible 1px image](https://twitter.com/Scott_Helme/status/2138230239595503641)**
   129 points by `coloneltcb` - [45 comments](https://news.ycombinator.com/item?id=51122603)

10. **[BBB(3, 3) > 10 ↑↑↑ 3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html)**
   168 points by `nickdrozd` - [51 comments](https://news.ycombinator.com/item?id=51125212)
