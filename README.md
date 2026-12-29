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

## Latest snapshot - [`2026-12-29.md`](./digests/2026-12-29.md)

_Captured 2026-12-29 14:37 UTC._

1. **[Google says attacker copied Gemini 4 Hydrogen and Carbon code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)**
   91 points by `acossta` - [41 comments](https://news.ycombinator.com/item?id=51104011)

2. **[Sony updates PlayStation privacy policy with AI rules users can't opt out of](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html)**
   333 points by `g0xA52A2A` - [193 comments](https://news.ycombinator.com/item?id=51102198)

3. **[Claimed Lean Proofs of Langlands Reciprocity, Grand Riemann, etc.](https://github.com/constantterm/gln/tree/main)**
   50 points by `hedgehog0` - [6 comments](https://news.ycombinator.com/item?id=51103319)

4. **[Taming Reward Seeking in Inkling 2 Small and Mini](https://thinkingmachines.ai/blog/taming-reward-seeking/)**
   66 points by `tosh` - [5 comments](https://news.ycombinator.com/item?id=51063549)

5. **[Those times the US military tried to shoot down the planet Venus](https://news.txst.edu/research-and-innovation/2026/us-military-tried-to-shoot-down-the-planet-venus.html)**
   139 points by `vincengomes` - [40 comments](https://news.ycombinator.com/item?id=51101836)

6. **[Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)**
   907 points by `matthieu_bl` - [648 comments](https://news.ycombinator.com/item?id=51097445)

7. **[Langlands reciprocity for GLₙ over number fields and Grand Riemann Hypothesis](https://github.com/constantterm/gln)**
   67 points by `eab-` - [19 comments](https://news.ycombinator.com/item?id=51102377)

8. **[Anthropic removes Claude feature that silently scanned your devices](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner)**
   256 points by `frabjoused` - [96 comments](https://news.ycombinator.com/item?id=51101985)

9. **[OpenRouter for Uncensored Models](https://openuncensored.com)**
   517 points by `mmh0000` - [176 comments](https://news.ycombinator.com/item?id=51097527)

10. **[The Mind of a DeepSeek Engineer](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer)**
   772 points by `airhangerf15` - [357 comments](https://news.ycombinator.com/item?id=51093131)
