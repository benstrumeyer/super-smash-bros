# Plan 1+ — Melee Local Setup Playbook (what's actually installed & how to run it)

This is the **practical, reproducible** companion to [01-slippi-ai-bot.md](./01-slippi-ai-bot.md). It records the real working setup on this machine (Windows 11), the exact commands, the gotchas we hit, and the lessons learned. Everything here was verified working on **2026-06-02/03**.

## Machine layout

| Thing | Path |
|---|---|
| slippi-ai repo + venv | `C:\Users\ben\repos\slippi-ai` (venv at `.venv`, Python **3.12**) |
| Melee v1.02 ISO (MD5 `0E63...A174`) | `C:\Users\ben\Downloads\Super Smash Bros. Melee (USA) (En,Ja) (v1.02).iso` |
| Slippi Dolphin (netplay, Ishiiruka-based) | `C:\Users\ben\AppData\Roaming\Slippi Launcher\netplay\` |
| Downloaded AI agents (140+) | `C:\Users\ben\repos\slippi-ai\models\agents\` |
| Melee mods (UnclePunch, 20XX, textures) | `C:\Users\ben\repos\slippi-ai\melee-mods\` |

---

## 1. Playing the AI bot (slippi-ai / Phillip)

### The keeper command (cracked Fox vs a Captain Falcon main)
```powershell
cd C:\Users\ben\repos\slippi-ai; .\.venv\Scripts\Activate.ps1
python scripts/eval_two.py --p1.type human --p2.ai.path '.\models\agents\fox_delay_18_vs_falcon' `
  --p2.character fox `
  --dolphin.path "C:\Users\ben\AppData\Roaming\Slippi Launcher\netplay" `
  --dolphin.iso "C:\Users\ben\Downloads\Super Smash Bros. Melee (USA) (En,Ja) (v1.02).iso" `
  --dolphin.infinite_time --dolphin.copy_home_directory
```
You = P1 (human). Bot = P2. Close the Dolphin window to stop.

### How "difficulty" actually works (this is the important part)
There is **no difficulty slider**. The bot's strength = **which agent file you load**. Each agent imitates real human play (RL-refined). Two key facts we learned the hard way:

- **`medium-v2` (the README's public model) is mid-tier** and locked to a generic "Master Player." It is NOT the cracked bot people play online. The cracked online bot is just a *stronger agent file*.
- **Do NOT lower `sample_temperature`.** These RL agents are tuned to run at their natural (default) temperature. Lowering it (e.g. 0.4) makes them **collapse into standing still**. Run them as-is. The lively dash-dancing/movement is correct, not "random."

### The agent catalog (`models\agents\`, 140+ files)
Difficulty ladder (weakest → strongest), per the Phillip Discord:
```
basic → silver → gold → medium → plat → diamond → master → gm → SFIL
   → <char>_d18_ditto_v4  →  <char>_d18_vs_<opponent>   (the strongest / "auto-*")
```
- **Rank agents** (one file plays all 12 chars, delay 21): `silver`, `gold`, `medium`, `plat`, `diamond`, `master`, `gm`, `SFIL`
- **Ditto specialists** (mirror experts, top tier): `fox_d18_ditto_v4` (strongest Fox), `falco_d18_ditto_v4`, `marth_d18_ditto_v3`, etc. (`d18` = hardest reactions, `d24` = easier)
- **Pro styles:** `fox_d21_ditto_hax_v3` (Hax Fox), `falcon_d18_ditto_gosu` (Gosu Falcon)
- **Matchup killers** = the single strongest opponent for *your* character. As a **Falcon main**, the ones tuned against you:

  | Bot char | Falcon-counter file |
  |---|---|
  | Fox | `fox_delay_18_vs_falcon` ← current pick |
  | Falco | `falco_d18_vs_falcon` |
  | Sheik | `sheik_d18_vs_falcon` |
  | Marth | `marth_d18_vs_falcon` |
  | Peach | `peach_d18_vs_falcon_v3` |
  | Puff | `puff_d18_vs_falcon` |
  | Pikachu | `pikachu_d18_vs_falcon` |
  | Luigi | `luigi_d18_vs_falcon` |
  | Yoshi | `yoshi_d18_vs_falcon` |
  | Ice Climbers | `ics_d21_vs_falcon_gm` / `_master` |

To swap agents, change `--p2.ai.path` and `--p2.character` to match the file. Get the full pack again from the Phillip Discord's released-agents Dropbox folder.

### Even-stronger bot online
The strongest agents Vlad runs aren't all downloadable — play them free on **twitch.tv/x_pilot** (or `x_pilot_bot`), where the `auto-*` meta picks the hardest delay-18 matchup agent for you.

### Launch troubleshooting (every crash we hit + fix)
- **`Could not find dolphin home directory`** → `--dolphin.path` must be the **folder** (`...\netplay`), NOT the `.exe`.
- **Dolphin opens but no game boots** → pass `--dolphin.iso` **explicitly**; auto-detect is bypassed when you give an explicit `--dolphin.path`.
- **`EnetDisconnected` right after "Connected to console"** → a **stray Dolphin or leftover `eval_two` python** from a previous run. Kill them first (see snippet below). Also: `EnetDisconnected` after a full game is just **you closing the window** — not a crash.
- **Always start clean:**
  ```powershell
  Get-Process | ? { $_.ProcessName -match 'Dolphin|Slippi' } | Stop-Process -Force
  Get-CimInstance Win32_Process -Filter "Name='python.exe'" | ? { $_.CommandLine -match 'eval_two' } | % { Stop-Process -Id $_.ProcessId -Force }
  ```

---

## 2. UnclePunch Training Mode ✅ built

- **ISO:** `C:\Users\ben\repos\slippi-ai\melee-mods\Training Mode v3.0.iso`
- **How it was built:** download [Training Mode v3.0 Alpha 7.2](https://github.com/UnclePunch/Training-Mode/releases) → it's a one-step **xdelta** patch over a vanilla 1.02 ISO:
  ```
  xdelta.exe -d -f -s <v1.02 ISO> patch.xdelta "Training Mode v3.0.iso"
  ```
- **To play:** open `Slippi Dolphin.exe` directly, add the ISO to the game list, launch.
- **What it gives you:** hitbox/hurtbox display, frame-advantage readout, save/load states, custom CPU DI/tech/getup, ledgedash + L-cancel trainers.

---

## 3. HD Texture Pack ✅ installed

- **Installed:** 5,748 HD PNGs (~917 MB) into `...\Slippi Launcher\netplay\User\Load\Textures\GALE01\`
  - Categories: **CSPs** (HD character-select portraits = CSS art), Dreamland + Slippi Stadium (HD stages), HD stock icons.
- **Source:** [papajefe/Slippi-HD](https://github.com/papajefe/Slippi-HD) (release `Slippi-HD.zip`).
- **Enabled via** `...\netplay\User\Config\GFX.ini`: `HiresTextures = True` + `CacheHiresTextures = True` (this Dolphin is **Ishiiruka-based**, so those are the right keys — not mainline's `LoadCustomTextures`).
- **Notes:** textures are **local/cosmetic only** — they show on your screen, work offline + unranked, don't affect netplay sync, and even show during bot matches (those copy this config).
- **To add more:** drop any pack's `GALE01` contents into that same folder.

### Texture/visual resources
- [assets.melee.tv](https://assets.melee.tv/) — Melee HD Asset Library (browse CSS + more)
- [ssbmtextures.com](https://ssbmtextures.com/) — "Definitive HD" pack, Hax/Altimor 1.03 HD, Vaporwave Melee
- [Animelee guide](https://davidvkimball.com/posts/the-ultimate-animelee-guide/) — full anime visual overhaul
- [Melee CSProject](https://github.com/AeonSSB/Melee-CSProject) — Blender source for custom renders/CSS

---

## 4. 20XX Training Hack Pack v5.0.2 ✅ built

- **ISO:** `C:\Users\ben\repos\slippi-ai\melee-mods\SSBM 20XXHP 5.0.2.iso` (MD5 `d926ba5b39551f5245fd655bc1dfeb3f` — verified against official).
- **How it was built:** download [`20XXHP.5.0.2.Creator.zip`](https://github.com/DRGN-DRC/20XX-HACK-PACK) → one-step xdelta patch over the vanilla 1.02 ISO:
  ```
  xdelta3 -d -s <v1.02 ISO> "SSBM, 20XXHP 5.0.2 patch.xdelta" "SSBM 20XXHP 5.0.2.iso"
  ```
- **To play:** open `Slippi Dolphin.exe`, add the ISO to the game list, launch.
- **What it gives you:** random/set DI & tech & getup, infinite shields, frame-data overlays, instant character/costume switching, stage/spawn control — the tournament-standard practice ISO, complementary to UnclePunch.

---

## Quick-reference: where the cracked feeling comes from
1. Right **agent file** (matchup-specific > ditto > rank tiers).
2. **Default temperature** (never lower it).
3. **Delay 18** agents (faster reactions than delay 21).
4. **Fox/Falco** agents are stronger than other characters.
