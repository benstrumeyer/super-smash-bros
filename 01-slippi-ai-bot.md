# Plan 1 — The slippi-ai Melee Bot ("Phillip II")

**Goal:** Run the existing Melee AI bot locally, then understand the pipeline well enough to train my own agent.

**What "Slippy" actually is:** The repo I cloned (`~/repos/slippi-ai`, from [`vladfi1/slippi-ai`](https://github.com/vladfi1/slippi-ai)) is **Slippi-AI, a.k.a. Phillip II** — Vlad Firoiu's Melee AI. It is *not* Slippi itself. Slippi (the netplay/replay mod for Melee) is a **dependency**: the bot drives a real copy of the game running in **Slippi Dolphin** with a **Melee v1.02 ISO**. The bot is the successor to the older [`vladfi1/phillip`](https://github.com/vladfi1/phillip) project — the original Phillip used pure deep reinforcement learning and is no longer active; this one starts with **behavioral cloning on Slippi replays** before any RL, which makes it play much more like a human.

There were no local commits from us — we'd cloned it and added a small style-guide `CLAUDE.md`. So this is a fresh start, not resumed work.

---

## Part A — Run the pre-trained bot (the realistic weekend project)

### Prerequisites
- **Slippi Dolphin** installed.
- A **Melee v1.02 NTSC ISO** (you must supply your own).
- **Python 3.12** specifically. The project requires `>=3.12`, but the `[tf]` install pulls **TensorFlow nightly** wheels, which can lag the newest interpreter — so pin to 3.12, not 3.13+, to avoid wheel-availability pain. *(README says it's tested on 3.12 and 3.13; 3.12 is the safer choice because of the nightly dependency.)*

### Steps
From the repo root (`~/repos/slippi-ai`):

```bash
pip install -e ".[tf]"
```

> ⚠️ **Windows:** you may need to [enable long paths](https://learn.microsoft.com/en-us/windows/win32/fileio/maximum-file-path-limitation?tabs=powershell#registry-setting-to-enable-long-paths) for the pip install to succeed.

Download the pre-trained **`medium-v2`** model (plays **12 different characters**) from the Dropbox link in the repo README. Then run a human-vs-bot match:

```bash
python scripts/eval_two.py --p1.type human --p2.ai.path <path/to/medium-v2> --dolphin.copy_home_directory
```

- Change the bot's character with `--p2.character <fox/falco/marth/...>`.
- `python scripts/eval_two.py --help` lists every option.

### Windows gotchas (from the README, verified)
- **No other Dolphin instance may be running** — a second Dolphin blocks the bot from sending inputs to the game.
- **`--dolphin.copy_home_directory`** is needed if you want to use your *own* Dolphin/controller config (otherwise it assumes a Wii-U adapter setup). You still specify which player (p1 or p2) is human.
- The script **auto-finds** Slippi Dolphin and your ISO. If it fails, pass them manually: `--dolphin.iso <path>` and `--dolphin.path <path>`.

### How it talks to the game
The bot reads game state and sends controller inputs through **[libmelee](https://github.com/altf4/libmelee)** (altf4's open Python 3 API for Melee bots, working over Slippi Online via Dolphin's named-pipe input). Internally, `eval_lib.py` reads a `GameState` (frame, stage, character positions) and `controller_lib.py` issues inputs (`press_button`, `tilt_analog`, `press_shoulder`, …).

> ⚠️ **Maintenance moved:** `altf4/libmelee` was **archived on 2026-01-25**. Active maintenance is now the fork **[`vladfi1/libmelee`](https://github.com/vladfi1/libmelee)** (same author as slippi-ai). Use the fork for current work — the slippi-ai install should already pull the right `melee` dependency, but keep this in mind if you hit libmelee issues.

---

## Part B — Train my own agent (the serious commitment)

Training is a **two-stage pipeline**:

### Stage 1 — Imitation learning (behavioral cloning)
Learn to imitate human play from a big dataset of Slippi replays.

1. **Build the dataset.** `slippi_db/parse_local.py` preprocesses your `.slp` replays into a `Parsed/` directory of per-game parquet files (plus a `parsed.sqlite`). A downstream step (`scripts/make_local_dataset.py`) produces the `meta.json` the trainer reads.
2. **Train.** Entry point `scripts/train.py` (see `scripts/imitation_example.sh` for args). Metrics log to **[wandb](https://wandb.ai/)** — set `WANDB_API_KEY`. Watch **`eval.policy.loss`**; stop training once it plateaus. Checkpoints write to `experiments/<tag>/latest.pkl`.

- **Hardware/time:** on a good GPU (the README cites a **3080 Ti**), imitation learning takes **a few days to a week**.

> ⚠️ **Path drift:** the README still documents the entry point as `scripts/train.py`, but in the current checkout the physical files were relocated under `slippi_ai/tf/scripts/` and `slippi_ai/jax/scripts/`. If `scripts/train.py` isn't where you expect, look there.

### Stage 2 — Reinforcement learning (self-play refinement)
Refine the imitation policy by having it play itself, using **PPO** (confirmed in `slippi_ai/rl/learner.py` — `PPOConfig`, clipped surrogate objective).

- `slippi_ai/rl/run.py` — trains a single agent in the ditto (mirror match).
- `slippi_ai/rl/train_two.py` — trains two agents simultaneously.
- See `scripts/rl_example.sh` for an example.

### The data problem (the real blocker for a beginner)
Most of the imitation training data is **Fizzi's anonymized ranked replay collections**, with the download **link in the [Slippi Discord](https://discord.gg/hfVTXGu)**. You'll need to join and find it. Players have also shared their own replays. *Open question: the exact dataset size and total disk/compute for the full pipeline (including how long the RL stage runs vs. the imitation stage) isn't documented — budget generously.*

### Dependency reality check
- The `[tf]` extra installs **unpinned `tf-nightly`** (`dm-sonnet`, `tf-nightly`, `tfp-nightly[tf]`; `tf-cuda` adds `tf-nightly[and-cuda]`). TensorFlow is **not** a core dependency — it's not in `requirements.txt`. Because nightly is unpinned, **installs are not reproducible over time and can break**. If you get a working environment, capture it (freeze/lockfile).

---

## Realistic assessment

| | Part A (run pre-trained) | Part B (train your own) |
|---|---|---|
| Effort | A weekend | Weeks, realistically |
| Hardware | Any machine that runs Dolphin | Strong CUDA GPU (≥3080 Ti) |
| Blockers | ISO, Python 3.12, Windows path/long-path quirks | Getting Fizzi's dataset, GPU time, then RL |
| Recommendation | **Start here.** Confirm the whole stack works first. | Do this only after Part A works and you've decided it's worth the GPU time. |

---

## Sources
- [vladfi1/slippi-ai — README](https://github.com/vladfi1/slippi-ai/blob/main/README.md) *(primary; also verified against local clone)*
- [vladfi1/slippi-ai — setup.cfg](https://github.com/vladfi1/slippi-ai/blob/main/setup.cfg) and [requirements.txt](https://github.com/vladfi1/slippi-ai/blob/main/requirements.txt) *(primary — Python 3.12 requirement, tf-nightly extra)*
- [DeepWiki: vladfi1/slippi-ai](https://deepwiki.com/vladfi1/slippi-ai) *(secondary — pipeline overview)*
- [altf4/libmelee](https://github.com/altf4/libmelee) *(primary — Dolphin interface; archived 2026-01-25, see [vladfi1/libmelee](https://github.com/vladfi1/libmelee))*
- [vladfi1/phillip](https://github.com/vladfi1/phillip) *(primary — predecessor project, now inactive)*
- [Slippi Discord](https://discord.gg/hfVTXGu) *(dataset link lives here)*
