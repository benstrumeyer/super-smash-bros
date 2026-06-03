# Plan 3 — "100-Man Melee, everyone in one arena"

**The idea:** I saw a YouTube short — *"100-Man Super Smash Bros Melee is Pure Chaos"* ([COCV2_bXFtY](https://www.youtube.com/shorts/COCV2_bXFtY)) — of what looked like tons of fighters in one Melee arena, and I want to bring that back / build it.

**This doc is the reality check.** The honest finding: "100 *humans* in one arena" is not a mod you can install — it's a from-scratch engine/netcode project. "100 *CPUs* in one arena" is the achievable, moddable version. Here's the full breakdown.

---

## First: what "100-Man Melee" officially means (and the ambiguity)

"100-Man Melee" is a **real, official Melee mode** — but it's **single-player**:
- You fight **100 AI opponents** (the **Fighting Wire Frames** — purple/pink wireframes based on Captain Falcon and Zelda) that spawn **one wave at a time** and get tougher as you go.
- Crucially, **at most 5 enemies are on screen at once.** They attack in groups of five; as you KO them, another appears until five are fighting again.
- In **Melee specifically, this mode is single-player only** (later games added 2-player co-op).

So the official mode is **not** "100 fighters in one arena" and **not** multiplayer. The stock engine caps a match at **4 players** and the Multi-Man mode at **5 simultaneous enemies**.

> ⚠️ **What the short actually shows is unconfirmed.** The research could not independently identify the specific video (COCV2_bXFtY) or its creator. Given the engine limits, footage genuinely showing "100 fighters at once" would imply **either a mod that raises the cap, or a misleading edit** (e.g. sped-up/cut footage of the normal 5-at-a-time mode, or a CPU-spawning mod). Worth tracking down the exact video before assuming it's a buildable thing.

---

## The hard limits (why "100 humans" isn't a mod)

| Limit | Value | Source |
|---|---|---|
| Max players in a stock Melee match | **4** | Engine design |
| Max simultaneous enemies in Multi-Man mode | **5** | SmashWiki |
| Max players in **Dolphin netplay** | **4** | [Dolphin netplay guide](https://dolphin-emu.org/docs/guides/netplay-guide/) |

Two separate ceilings stack against the moonshot:
1. **The game engine** was built for 4 fighters. Player slots, HUD, camera, object/memory budgets, hit-detection — all assume ≤4 (plus a handful of Multi-Man wireframes).
2. **The netcode** (Dolphin/Slippi netplay) is built for **4 players** max. Slippi's rollback netcode is specifically a **4-player** P2P system. There's no documented mod that puts >4 *humans* into one Melee netplay match.

**Conclusion:** 100 *human* players in one synchronized Melee arena is not achievable by modding Melee. It would be a **new networked game** that merely looks like Melee.

---

## The two honest versions of this project

### Version A — "100 CPUs in one arena" (achievable, moddable)
The realistic way to recreate the *chaos* of the short:
- Use **m-ex** (see [Plan 2](./02-modding-options.md)) to push the engine past its stock fighter/enemy limits — m-ex injects custom C code and is the tool people use to expand Melee beyond its built-in caps.
- Spawn many **AI/CPU** fighters in one arena. This is bounded by **memory, object limits, and framerate**, not by netcode — so the practical ceiling is "how much can Dolphin render before it chugs," not a hard 4.
- This is a **single-machine** experience (you + a horde of CPUs), exactly the "pure chaos" vibe. **This is the version I should actually prototype.**

> Caveat: I did not find a *documented, existing* Melee mod that cleanly raises the simultaneous-fighter cap to anywhere near 100. m-ex makes it *possible in principle* (custom C, content expansion), but this would be real engine-hacking R&D, not a download. Treat "how high can the count actually go" as the **first experiment**.

### Version B — "100 humans in one arena" (a from-scratch project)
If the dream is genuinely 100 *people* playing at once, the realistic path is **not Melee** at all:
- Build (or mod) a **Smash-like game with an authoritative-server / large-scale netcode architecture** — the opposite of Melee's 4-player P2P rollback model. Think battle-royale-style netcode: one server holds the truth, clients send inputs, server broadcasts state, with interest management so each client only syncs nearby fighters.
- Candidate substrates: a custom engine (Godot/Unity) with Smash-like physics, or a heavily-modded platform fighter that's *designed* to be extended. Melee's engine and netcode are the wrong foundation for this.
- This is a **months-to-years, multi-discipline** effort (engine + netcode + art + balance). It's a "someday flagship," not a weekend.

---

## Recommended next steps

1. **Find the source video.** Identify COCV2_bXFtY's creator and whether it's a real mod, a CPU-spawn hack, or an edit. That single data point decides everything.
2. **Prototype Version A.** Get m-ex running, then experiment with how many CPU fighters one arena can hold before it breaks. That's the fun, achievable "100-man chaos."
3. **Park Version B** as a long-term moonshot — and if it ever happens, build it as a *new* large-scale networked fighter, not as a Melee mod.

---

## Confidence & caveats
- **High confidence:** the official 100-Man mode mechanics (single-player, Fighting Wire Frames, 5-on-screen cap) and the 4-player ceilings for both the engine and Dolphin netplay — all from SmashWiki and Dolphin's own docs.
- **Inferred, not confirmed:** what the specific YouTube short shows. The official-vs-mod call is based on documented engine limits, **not** on viewing the video.
- **Open:** whether any community mod actually raises the simultaneous-fighter or netplay-player count, and the true modded ceiling for CPU count via m-ex. These weren't found documented — they're the experiments to run.

## Sources
- [SmashWiki: Multi-Man Smash](https://www.ssbwiki.com/Multi-Man_mode) · [SmashWiki: 100-Man Smash](https://www.ssbwiki.com/100-Man_Smash) · [SmashWiki: Fighting Wire Frames](https://www.ssbwiki.com/Fighting_Wire_Frames)
- [Dolphin Emulator — Netplay Guide](https://dolphin-emu.org/docs/guides/netplay-guide/) *(4-player cap)*
- [SmashWiki: Project Slippi](https://www.ssbwiki.com/Project_Slippi) *(rollback netcode context)*
- [akaneia/m-ex](https://github.com/akaneia/m-ex) *(engine-expansion tool — see Plan 2)*
- Origin: [YouTube short COCV2_bXFtY](https://www.youtube.com/shorts/COCV2_bXFtY) *(creator/project unidentified)*
