# Plan 2 — Smash Modding Options ("what can I mod?")

**Goal:** Understand the full landscape of what's moddable across the Smash games, then pick the best base for my real interest: **creating custom characters.**

Short version up front: **adding brand-new playable characters** is a specialized thing. Most "modding" is skins, stages, music, and gameplay tweaks — all much easier. The games with engines *purpose-built* for adding **new character slots** are **Melee (m-ex)** and **the Brawl line (BrawlEx → Super Smash REX)**. Everything below is organized by game, with a recommendation at the end.

---

## Melee

| What | Tool | Difficulty | Notes |
|---|---|---|---|
| Training/practice features, debug, dev tools | **20XX Hack Pack**, **UnclePunch Training Mode** | Easy (just play it) | The standard "modded Melee" most people mean. |
| **New characters & new roster slots** | **m-ex System** ([akaneia/m-ex](https://github.com/akaneia/m-ex), Team Akaneia) | **Hard** | The real custom-character engine for Melee. |
| Custom stages, gameplay code | m-ex (custom C code injection) | Hard | m-ex executes custom code stored in fighter/stage files. |
| Netplay + replays | **Slippi** | Easy | Also what the Plan 1 bot runs on. |

**m-ex** is a framework for **Melee v1.02** that allows "expansion of content" by **injecting custom C code** into the game engine — it supports execution of code stored within fighter and stage files, with header files for writing your own. It's essentially limitless, but it's low-level C work. The proof it works: the **Akaneia Build** used m-ex to expand the roster from **26 → 33 characters** (7 brand-new fighters).

> Attribution note: UnclePunch is also heavily credited in the m-ex ecosystem, so it's a shared community effort, not a single author.

---

## Brawl line (Brawl → Project M → Project+ → PMEX REMIX → Super Smash REX)

This is the most active scene for **custom characters**, because the engine work for adding slots is mature here.

| What | Tool | Difficulty | Notes |
|---|---|---|---|
| Moveset editing | **PSA** + **BrawlBox** | Medium | Edit/author character movesets. |
| Costumes, skins, stages, music | **BrawlBox**, **Brawl Vault** library | Easy–Medium | Huge existing library of community content. |
| **New character slots** | **BrawlEx** | **Hard** | The engine that lets you add fighters beyond the base roster. |
| Easy install of mods | **BrawlInstaller** ([squidgy617/BrawlInstallerPlugins](https://github.com/squidgy617/BrawlInstallerPlugins)) | Easier | Modern BrawlCrate plugin suite that automates a lot of the painful BrawlEx config. |
| Ready-made giant-roster builds | **PMEX REMIX → Super Smash REX** | Play / extend | See below. |

**The PMEX REMIX → REX timeline (important — the landscape shifted):**
- **PMEX REMIX** development **officially ended 2024-02-18**.
- The team moved to the spiritual successor, **Super Smash REX** ("REX"). **"Version 0" of REX released 2025-10-07**, adding 9 more fighters on top of the already-large PMEX REMIX roster.
- These builds support **extending the character-select screen** well beyond stock — e.g. dropping in a community `sc_selcharacter.pac` adds 12 extra CSS slots, and expanded setups support **up to 72 slots**.

So on the Brawl path, you can either (a) build characters from scratch with **BrawlEx + PSA/BrawlBox**, or (b) start from **REX**, which already has the slot-expansion plumbing done and a massive roster to learn from / extend.

---

## Smash Ultimate

| What | Tool | Difficulty | Notes |
|---|---|---|---|
| Skins, models, music, menus, gameplay overhauls, per-costume configs | **ARCropolis** (+ **Skyline**) | Easy–Medium for skins | The dominant modern framework. |
| **Genuinely new playable characters** | ARCropolis/Skyline | **Hardest** | Mature for file-replacement mods; adding wholly new fighters is comparatively much harder than m-ex/BrawlEx. |

**ARCropolis** ([Raytwo/ARCropolis](https://github.com/Raytwo/ARCropolis)) is a Skyline plugin that **replaces individual game files as they load in memory at runtime** (rather than patching a ROM dump). It has a developer API and powers everything from skins to full gameplay overhauls (e.g. HewDraw Remix). **Skyline** ([skyline-dev/skyline](https://github.com/skyline-dev/skyline)) is the underlying runtime code-hooking layer. Great for skins/models/music; **new characters are the frontier, not the well-trodden path**.

---

## Smash 64

| What | Tool | Difficulty | Notes |
|---|---|---|---|
| New characters + gameplay overhaul | **Smash Remix** ([JSsixtyfour/smashremix](https://github.com/JSsixtyfour/smashremix)) | Play it | ROM hack: **+18 new "Remix Characters"** on top of the original 12 (30 total). |

**Smash Remix** is a gameplay ROM hack of the N64 original, distributed as an **xdelta patch** over a Super Smash Bros. (U) `.z64` ROM. Current release **v2.0.1 (early 2026)** — the devs state **no further new characters are planned**, so it's a finished-ish product to enjoy rather than a base to build new fighters on.

---

## Recommendation: best base for **custom characters**

If the goal is **creating** custom characters (not just skins), the two real options are **Melee/m-ex** and **Brawl/BrawlEx (REX)**:

### Pick **Melee + m-ex** if…
- You want it to tie into the **Slippi** ecosystem and the **slippi-ai bot** (Plan 1) — same game, same netplay layer.
- You're comfortable with **low-level C** and a steeper, more bespoke workflow.
- You want the smallest, most "pro-scene-adjacent" community.

### Pick **Brawl + BrawlEx / Super Smash REX** if…
- You want **maximum roster-slot flexibility** and the **largest existing library** of custom characters to learn from and remix (Brawl Vault, REX's huge roster).
- You'd rather use **GUI-ish tools** (BrawlBox, BrawlInstaller, PSA) than write C.
- You're okay that it's a separate ecosystem from Slippi/the bot.

**My lean:** if the custom-character work is its own project, **Brawl/REX is the gentler on-ramp** (better tooling, bigger reference library, slot-expansion already solved). **Melee/m-ex is the better fit only if I specifically want it to connect to Plan 1 (the bot) and Slippi netplay.** Start by installing a REX build and editing one existing character before committing to building one from zero.

---

## Confidence & caveats

- **High confidence (primary sources):** m-ex's mechanism and the Akaneia +7 characters; ARCropolis/Skyline for Ultimate; Smash Remix for 64.
- **Medium confidence (forum/wiki + synthesis):** the Brawl-engine specifics (BrawlEx, PMEX REMIX→REX timeline, CSS slot counts, BrawlInstaller). These come from Smashboards/community wikis and targeted follow-up searches rather than a single authoritative primary source — treat exact numbers (12 extra slots, 72 max, +9 fighters) as community-reported.
- The cross-game "best base" ranking is **my synthesis**, weighted toward the strongest evidence (Melee m-ex), not a single sourced claim. Validate by actually trying a build before deciding.

## Sources
- [akaneia/m-ex](https://github.com/akaneia/m-ex) · [SmashWiki: The Akaneia Build](https://www.ssbwiki.com/The_Akaneia_Build) · [Upcomer: Beyond Melee](https://upcomer.com/beyond-melee-the-new-fan-mod-to-shake-up-the-smash-community/)
- [Raytwo/ARCropolis](https://github.com/Raytwo/ARCropolis) · [skyline-dev/skyline](https://github.com/skyline-dev/skyline) · [SmashWiki: List of modification software](https://www.ssbwiki.com/List_of_modification_software)
- [JSsixtyfour/smashremix](https://github.com/JSsixtyfour/smashremix) · [SmashWiki: Smash Remix](https://www.ssbwiki.com/Smash_Remix)
- [Project M + BrawlEx starter's guide (Smashboards)](https://smashboards.com/threads/updated-5-22-project-m-brawlex-a-starters-guide.430430/) · [Adding characters with BrawlEx](https://github.com/Project-M-CC/Project-M-CC/wiki/Adding-characters-with-BrawlEx)
- [PMEX REMIX / REX Wiki](https://pmexremix.miraheze.org/wiki/PMEX_REMIX) · [squidgy617/BrawlInstallerPlugins](https://github.com/squidgy617/BrawlInstallerPlugins)
