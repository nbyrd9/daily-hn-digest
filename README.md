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

## Latest snapshot - [`2026-12-23.md`](./digests/2026-12-23.md)

_Captured 2026-12-23 15:54 UTC._

1. **[Undocumented Hacker News Features](https://github.com/minimaxir/hacker-news-undocumented)**
   279 points by `matheusmoreira` - [79 comments](https://news.ycombinator.com/item?id=51022690)

2. **[Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex)**
   105 points by `erfanzar` - [17 comments](https://news.ycombinator.com/item?id=51022963)

3. **[Tell HN: Claude Is Stopping My Everything](https://news.ycombinator.com/item?id=51019938)**
   1098 points by `cik` - [436 comments](https://news.ycombinator.com/item?id=51019938)

4. **[Is Technological Stagnation Behind Construction's Poor Productivity?](https://www.construction-physics.com/p/is-technological-stagnation-behind)**
   31 points by `crescit_eundo` - [36 comments](https://news.ycombinator.com/item?id=51023871)

5. **[GLM-5.4 Weights Released](https://huggingface.co/zai-org/GLM-5.4)**
   122 points by `leumon` - [22 comments](https://news.ycombinator.com/item?id=51023701)

6. **[The UK Web Archive: continuing our work behind the scenes](https://www.bl.uk/stories/blogs/posts/the-uk-web-archive-continuing-our-work-behind-the-scenes)**
   52 points by `latein` - [2 comments](https://news.ycombinator.com/item?id=51022194)

7. **[Companies Race to Make Their Cochlear Implants Invisible](https://spectrum.ieee.org/fully-implantable-cochlear-implant-device)**
   45 points by `sohkamyung` - [23 comments](https://news.ycombinator.com/item?id=51022222)

8. **[Claude 5.6 kills guaranteed JSON outputs and bills you when it fails](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)**
   173 points by `cromka` - [59 comments](https://news.ycombinator.com/item?id=51022703)

9. **[Moonshot Kimi 3.2 Flash](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)**
   324 points by `ma2kx` - [101 comments](https://news.ycombinator.com/item?id=51019176)

10. **[Ask HN: Will "AI Safety and Guardrails" ultimately lead us to a dystopia?](https://news.ycombinator.com/item?id=51020354)**
   341 points by `fouc` - [238 comments](https://news.ycombinator.com/item?id=51020354)
