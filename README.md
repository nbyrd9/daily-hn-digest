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

## Latest snapshot - [`2026-12-25.md`](./digests/2026-12-25.md)

_Captured 2026-12-25 18:06 UTC._

1. **[Found a backdoor on my NixOS laptop](https://discourse.nixos.org/t/found-a-backdoor-on-my-nixos-laptop-disguised-as-a-nix-update-service/80793)**
   313 points by `aendruk` - [185 comments](https://news.ycombinator.com/item?id=51050196)

2. **[Inference Cooperative is AI under users' control](https://docs.inference.coop/)**
   89 points by `ntnsndr` - [20 comments](https://news.ycombinator.com/item?id=51050669)

3. **[The Grug Brained Developer (2022)](https://grugbrain.dev/)**
   404 points by `tosh` - [134 comments](https://news.ycombinator.com/item?id=51049398)

4. **[Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528)**
   115 points by `dmitriisn` - [77 comments](https://news.ycombinator.com/item?id=51050528)

5. **[KFC Japan breach exposes up to 17.45M app accounts](https://japan.kfc.co.jp/news_release/8208)**
   180 points by `frostbyte64` - [107 comments](https://news.ycombinator.com/item?id=51048325)

6. **[France suspends online fine payments after ANSSI confirms compromise](https://hol.org/blog/france-antai-amendes-fine-payment-suspended)**
   91 points by `Michael_Kantor` - [24 comments](https://news.ycombinator.com/item?id=51048999)

7. **[Show HN: Kiri – macOS text editor with SSH, GB files, and live Markdown preview](https://github.com/ErikHellman/kiri/)**
   13 points by `ehellman` - [10 comments](https://news.ycombinator.com/item?id=51051509)

8. **[Opus disagreed with my decisions changed my project and lied about it](https://twitter.com/ky__zo/status/2136193907243286847)**
   615 points by `kyzo` - [247 comments](https://news.ycombinator.com/item?id=51048937)

9. **[What's New in Ruby 4.1, Compared with Ruby 4.0 and 3.4](https://codewithrails.com/blog/ruby-4-1-whats-new/)**
   46 points by `drchiu` - [4 comments](https://news.ycombinator.com/item?id=51049653)

10. **[Christmas HN Edition?](https://news.ycombinator.com/item?id=51050983)**
   56 points by `hmokiguess` - [22 comments](https://news.ycombinator.com/item?id=51050983)
