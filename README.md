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

_Captured 2026-11-29 22:42 UTC._

1. **[MIT cryptography workshop had a panel on "Understanding the Anthropic results"](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3)**
   97 points by `nettlin` - [29 comments](https://news.ycombinator.com/item?id=50692564)

2. **[Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/)**
   537 points by `amaccuish` - [272 comments](https://news.ycombinator.com/item?id=50690685)

3. **[How the US Economy Works – an interactive map](https://economy.fogpier.com/)**
   88 points by `Indian_in_US` - [28 comments](https://news.ycombinator.com/item?id=50691676)

4. **[If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/)**
   223 points by `madflojo` - [55 comments](https://news.ycombinator.com/item?id=50689816)

5. **[TrojanMaxxing: One-shotting VLM backdoors with weight-space programming](https://arxiv.org/abs/2611.27425)**
   171 points by `hvp1621` - [64 comments](https://news.ycombinator.com/item?id=50689903)

6. **[Nearly 2B credentials exposed in a publicly accessible database](https://www.expressvpn.com/research/2billion-credentials-exposed)**
   155 points by `basilgohar` - [70 comments](https://news.ycombinator.com/item?id=50690043)

7. **[The End of Robot Learning and the Last Research Agenda](https://vedder.io/misc/end_of_robot_learning.html)**
   9 points by `gmays` - [3 comments](https://news.ycombinator.com/item?id=50692592)

8. **[Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890)**
   560 points by `bloopernova` - [287 comments](https://news.ycombinator.com/item?id=50686688)

9. **[Microplastics in household dust](https://idw-online.de/en/news881452)**
   98 points by `randycupertino` - [121 comments](https://news.ycombinator.com/item?id=50690267)

10. **[Underrated reasons to be thankful VI](https://dynomight.net/thanks-6/)**
   86 points by `Curiositry` - [30 comments](https://news.ycombinator.com/item?id=50690404)
