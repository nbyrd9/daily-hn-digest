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

## Latest snapshot - [`2026-12-26.md`](./digests/2026-12-26.md)

_Captured 2026-12-26 18:28 UTC._

1. **[Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap)**
   263 points by `ksec` - [109 comments](https://news.ycombinator.com/item?id=51062875)

2. **[Everyone is building something and no one is using anything](https://news.ycombinator.com/item?id=51061881)**
   522 points by `thelamer` - [377 comments](https://news.ycombinator.com/item?id=51061881)

3. **[Global Blackboard service outage due to security incident](https://status.blackboard.com/incidents/c35ypdd8l8zq)**
   64 points by `dwm` - [16 comments](https://news.ycombinator.com/item?id=51062716)

4. **[Pill designed to remove radioactive metals well tolerated in first human trial](https://www.michiganmedicine.org/health-lab/pill-designed-remove-radioactive-metals-well-tolerated-first-human-trial)**
   26 points by `geox` - [1 comments](https://news.ycombinator.com/item?id=51055663)

5. **[Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)**
   18 points by `acossta` - [1 comments](https://news.ycombinator.com/item?id=51063954)

6. **[We are investigating a security incident affecting the Gem platform](https://status.gem.com)**
   76 points by `jequals5` - [44 comments](https://news.ycombinator.com/item?id=51061402)

7. **[Simpler, Faster, Alternative to Nix](https://namios.dev/#)**
   222 points by `kunnbb` - [112 comments](https://news.ycombinator.com/item?id=51060641)

8. **[The bitter lesson of biology: Compute doesn’t always win](https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology)**
   57 points by `JohnHammersley` - [67 comments](https://news.ycombinator.com/item?id=51061657)

9. **[Building a Private AI Homelab](https://www.warman.life/blog/2026-12-25-private-ai-homelab/)**
   18 points by `shaunatfe` - [0 comments](https://news.ycombinator.com/item?id=51053076)

10. **[Roughly Here: Finds where you are from network delay alone](https://roughlyhere.com/)**
   31 points by `theanonymousone` - [16 comments](https://news.ycombinator.com/item?id=51053815)
