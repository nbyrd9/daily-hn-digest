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

## Latest snapshot - [`2026-12-04.md`](./digests/2026-12-04.md)

_Captured 2026-12-04 07:42 UTC._

1. **[Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)**
   117 points by `arwt` - [64 comments](https://news.ycombinator.com/item?id=50756729)

2. **[I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai)**
   466 points by `James_Stryker_D` - [246 comments](https://news.ycombinator.com/item?id=50754860)

3. **[Memtest86 v9.10 adds NUMA support for multi-socket servers](https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10)**
   69 points by `FiderHi` - [2 comments](https://news.ycombinator.com/item?id=50756380)

4. **[How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html)**
   631 points by `ModelForge` - [500 comments](https://news.ycombinator.com/item?id=50748168)

5. **[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
   562 points by `Philpax` - [125 comments](https://news.ycombinator.com/item?id=50755448)

6. **[Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090)**
   300 points by `bobbitybobob` - [61 comments](https://news.ycombinator.com/item?id=50751970)

7. **[Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone)**
   819 points by `kylebarron` - [273 comments](https://news.ycombinator.com/item?id=50749139)

8. **[Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/)**
   823 points by `jupenur` - [421 comments](https://news.ycombinator.com/item?id=50744609)

9. **[Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange)**
   402 points by `tatersolid` - [70 comments](https://news.ycombinator.com/item?id=50750276)

10. **[MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4)**
   479 points by `cmrdporcupine` - [158 comments](https://news.ycombinator.com/item?id=50747624)
