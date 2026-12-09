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

## Latest snapshot - [`2026-12-09.md`](./digests/2026-12-09.md)

_Captured 2026-12-09 01:22 UTC._

1. **[Nano Banana 3](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)**
   824 points by `ollin` - [405 comments](https://news.ycombinator.com/item?id=50810966)

2. **[Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html)**
   183 points by `tptacek` - [63 comments](https://news.ycombinator.com/item?id=50813672)

3. **[Vega](https://www.nianticspatial.com/blog/vega)**
   267 points by `lnivlac` - [71 comments](https://news.ycombinator.com/item?id=50813095)

4. **[On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end)**
   647 points by `encyclopedism` - [471 comments](https://news.ycombinator.com/item?id=50809071)

5. **[State of AI, 2026](https://openrouter.ai/state-of-ai/2026)**
   294 points by `vinhnx` - [112 comments](https://news.ycombinator.com/item?id=50810899)

6. **[After the Lead Detonation in Iowa](https://www.science.org/content/blog-post/after-lead-detonation-iowa)**
   282 points by `maxall4` - [168 comments](https://news.ycombinator.com/item?id=50814491)

7. **[The Long-Haul Legend of Mudflap Girl, the Busty Goddess of the Road (2021)](https://melmagazine.com/en-us/story/mudflap-girl)**
   14 points by `NaOH` - [0 comments](https://news.ycombinator.com/item?id=50765947)

8. **[The New Autodidacts](https://yalereview.org/article/charlie-tyson-new-autodidacts)**
   103 points by `samclemens` - [52 comments](https://news.ycombinator.com/item?id=50804628)

9. **[Why did big pharmaceutical companies abandon antibiotics?](https://www.construction-physics.com/p/why-did-big-pharmaceutical-companies)**
   84 points by `Brajeshwar` - [58 comments](https://news.ycombinator.com/item?id=50773150)

10. **[Life has seven secrets but I can only remember one at a time](https://www.experimental-history.com/p/life-has-seven-secrets-but-i-can)**
   195 points by `rafaelc` - [69 comments](https://news.ycombinator.com/item?id=50810573)
