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

_Captured 2026-12-27 01:08 UTC._

1. **[Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)**
   758 points by `ksec` - [322 comments](https://news.ycombinator.com/item?id=51062875)

2. **[Is buffer overflow detection already clean in Qwen3-32B?](https://www.lesswrong.com/posts/iq55dAWX7m2EYP6SZ/is-buffer-overflow-detection-already-clean-in-qwen3-32b)**
   109 points by `dguard` - [21 comments](https://news.ycombinator.com/item?id=51066798)

3. **[UK Pirate Radio – Archive of British pirate radio stations](https://ukpirateradio.co.uk/)**
   124 points by `rdmuser` - [36 comments](https://news.ycombinator.com/item?id=51066416)

4. **[Tell HN: Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881)**
   1256 points by `thelamer` - [922 comments](https://news.ycombinator.com/item?id=51061881)

5. **[Pill designed to remove radioactive metals well tolerated in first human trial](https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial)**
   247 points by `geox` - [57 comments](https://news.ycombinator.com/item?id=51055663)

6. **[C/C++: Faster Than Light Compiler](https://rysana.com/ftlc)**
   109 points by `magoghm` - [72 comments](https://news.ycombinator.com/item?id=51066178)

7. **[The Art of the Holzhausen](https://slate.com/life/2026/01/holzhausen-woodpile-stack-house-german-scandinavian.html)**
   22 points by `flannery` - [4 comments](https://news.ycombinator.com/item?id=51068052)

8. **[Pebble mosaic found at the school where Aristotle taught Alexander the Great](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/)**
   159 points by `geox` - [37 comments](https://news.ycombinator.com/item?id=51057952)

9. **[Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)**
   138 points by `acossta` - [65 comments](https://news.ycombinator.com/item?id=51063954)

10. **[The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology)**
   254 points by `JohnHammersley` - [298 comments](https://news.ycombinator.com/item?id=51061657)
