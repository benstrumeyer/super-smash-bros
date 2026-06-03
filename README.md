# Super Smash Bros — Projects & Research

A personal research repo collecting my Super Smash Bros. plans: running and training a Melee AI bot, exploring the modding landscape (especially custom characters), and figuring out the "100 fighters in one arena" moonshot.

Each plan is its own standalone doc. Everything here is researched and cited — see the **Sources** section at the bottom of each doc. Last researched: **2026-06-02**.

## The three plans

| # | Plan | Status | Doc |
|---|------|--------|-----|
| 1 | **slippi-ai bot** — run the existing Melee AI locally, then train my own | ✅ **Running** — cracked Fox bot working vs my Falcon | [01-slippi-ai-bot.md](./01-slippi-ai-bot.md) |
| 1+ | **Local setup playbook** — exact working commands, agent catalog, mods (UnclePunch/20XX/textures) | ✅ **Set up & verified** | [04-melee-playbook.md](./04-melee-playbook.md) |
| 2 | **Modding survey** — what can actually be modded across all Smash games, and the best base for *custom characters* | Research done; no build started | [02-modding-options.md](./02-modding-options.md) |
| 3 | **100-Man Melee** — the "everyone in one arena" idea | Feasibility researched; reality-check inside | [03-100-man-melee.md](./03-100-man-melee.md) |

## TL;DR of what the research found

- **Bot (Plan 1):** Running the *pre-trained* bot is a realistic weekend project. Training my *own* from scratch is a serious commitment — days-to-a-week of GPU time (~RTX 3080 Ti) just for the imitation stage, plus getting Fizzi's replay dataset from the Slippi Discord, then RL on top of that.
- **Custom characters (Plan 2):** The two engines actually *built* for adding brand-new character slots are **m-ex** (for Melee) and **BrawlEx / Super Smash REX** (the Brawl line). Smash Ultimate modding (ARCropolis) is mature for *skins* but adding wholly new fighters is harder. Pick **Melee/m-ex** if I want it to tie into Slippi + the slippi-ai bot; pick **Brawl/REX** if I want maximum roster flexibility and a big existing custom-character library.
- **100-Man (Plan 3):** Reality check — Melee's *official* "100-Man" mode is single-player vs. AI wireframes that spawn one at a time (max **5** on screen), and Dolphin netplay caps at **4** players. So "100 humans in one arena" is **not a mod** — it's a from-scratch engine/netcode project. "100 *CPUs* in one arena" is the moddable, achievable version. Details and a realistic architecture inside.

## Open questions still worth chasing

- Plan 3: Exact project/creator behind the YouTube short that started this ([COCV2_bXFtY](https://www.youtube.com/shorts/COCV2_bXFtY)) — could not be independently identified. Is there *any* documented Melee mod that raises the 4-player / 5-enemy simultaneous cap?
- Plan 1: Real end-to-end disk + time + dataset-size numbers for the full beginner pipeline, including the RL stage (the few-days-to-a-week figure is for imitation only).
- Plan 2: Hands-on difficulty comparison of m-ex vs. BrawlEx/REX once I actually try building a character.

> Research note: findings were produced by a multi-source harness that fact-checked each claim with a 3-vote adversarial pass (25/25 claims confirmed, 0 refuted), then supplemented with targeted follow-up searches. High-confidence items are anchored to primary sources (project repos, SmashWiki, Dolphin docs); anything synthesized or inferred is labeled as such in the per-doc notes.
