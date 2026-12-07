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

## Latest snapshot - [`2026-12-07.md`](./digests/2026-12-07.md)

_Captured 2026-12-07 02:47 UTC._

1. **[Making open-source models reliable research assistants for mathematicians](https://hy.tencent.ai/research/hymath?langVersion=en)**
   801 points by `iamjs` - [295 comments](https://news.ycombinator.com/item?id=50784883)

2. **[Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html)**
   32 points by `fireflysentinel` - [8 comments](https://news.ycombinator.com/item?id=50790089)

3. **[Open source firmware for MediaTek MT7601U USB WiFi cards](https://github.com/matu6968/open-mt7601u-fw)**
   110 points by `mateusz6768` - [31 comments](https://news.ycombinator.com/item?id=50788025)

4. **[Cracking the cryptogram in a Zürich law firm's window](https://www.dogatekin.com/blog/zurich-cryptogram/)**
   439 points by `thetrustworthy` - [74 comments](https://news.ycombinator.com/item?id=50785014)

5. **[NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/)**
   163 points by `m-hodges` - [139 comments](https://news.ycombinator.com/item?id=50787397)

6. **[I randomly started caring about coconut water](https://natewooding.com/blog/how-i-randomly-started-caring-about-coconut-water.html)**
   344 points by `mcbobgorge` - [221 comments](https://news.ycombinator.com/item?id=50716851)

7. **[Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/)**
   79 points by `stingrae` - [8 comments](https://news.ycombinator.com/item?id=50788058)

8. **[LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)**
   774 points by `supermatt` - [283 comments](https://news.ycombinator.com/item?id=50783703)

9. **[A Wave of Data Leaks in Japan Comes from a Single Marketing Tool](https://unseen-japan.com/karte-data-leak-japan-banks/)**
   32 points by `gnabgib` - [5 comments](https://news.ycombinator.com/item?id=50788834)

10. **[Mt. Gox still hasn't finished paying creditors, 12 years on](https://blog.everstrike.io/mt-gox-repayment-timeline/)**
   268 points by `martin_hansen` - [181 comments](https://news.ycombinator.com/item?id=50784058)
