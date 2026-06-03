# 100-Man MeleeLight — Phase 1 Design (Local FFA)

**Date:** 2026-06-03
**Status:** Approved (design); pending spec review → implementation plan
**Scope of this doc:** Phase 1 (local) in full detail. Phase 2 (online) and items are sketched as Future Work only.

---

## 1. Goal

Fork [schmooblidon/meleelight](https://github.com/schmooblidon/meleelight) (MIT) into a **free-for-all, last-fighter-standing brawl for ~100 fighters in one arena**, running **locally** (single machine): one human on a GameCube controller plus ~99 CPUs, fought to a single survivor at a stable frame rate, with a camera that keeps the swarm watchable.

This is **Phase 1 of a two-phase project**. The local simulation built here becomes, unchanged, the authoritative server in Phase 2 (100 humans online). Designing Phase 1 as a clean, headless-capable simulation core is therefore a hard requirement, not a nicety.

### Success criteria (Phase 1 is "done" when…)
- ~100 fighters (1 human via GC controller + CPUs) spawn into one stage and fight **FFA last-man-standing** to a single survivor.
- Frame rate stays at/near **60 fps** during peak chaos on the author's PC (instrumented, not eyeballed).
- The **dynamic-zoom camera** keeps the action framed and readable throughout.
- We have a measured number for **simulation cost per frame at 100 fighters** (the key input to Phase 2 feasibility).

### Non-goals (explicitly out of scope for Phase 1)
- ❌ Any networking / lobby / rooms (Phase 2)
- ❌ Items (possible much later; not now)
- ❌ New characters or art (use the existing 5: Fox, Falco, Falcon, Marth, Puff)
- ❌ Interest management (cut — full broadcast is cheap enough in Phase 2)
- ❌ Matchmaking / accounts

---

## 2. Background (current MeleeLight, verified)

- **Stack:** JavaScript, Webpack + Babel, Flow types, jQuery + Howler. Node `8.9.1` engine pin (old — see Risks). Renders to canvas.
- **Game loop:** `gameTick(oldInputBuffers)` (`src/main/main.js:909`) advances the simulation; `update(i, inputBuffers)` (`:888`) updates one player; `renderTick` drives rendering via `requestAnimationFrame` (`:1154`).
- **Player model (the thing we change):** a `player[]` array indexed by **port**, with `ports` (count), `activePorts`, and `playerType = [-1,-1,-1,-1]`. The 4-player cap is enforced by literal `if (ports < 4)` checks and `for (k = 0; k < ports; k++)` loops. Players are added via `addPlayer(port, type)`.
- **Stocks:** `player[i].stocks` already exists (default `4` in `src/main/player.js:148`; a mode sets `1` at `main.js:1322`); stock loss rendering via `lostStockQueue` in `src/main/render.js`.
- **CPU AI:** exists at `src/main/ai.js`.
- **Physics/collision:** `src/physics/` — `hitDetection.js`, `environmentalCollision.js`, `interpolatedCollision.js`, `article.js`.
- **Input:** `src/input/gamepad/` is a full subsystem — browser Gamepad API, a controller database (`gamepadInfoList.js`), per-stick **calibration** (`gamepadCalibration.js`), and **GameCube stick cardinals** (`defaults.js: gamecubeCardinals`). GC controllers are already supported (adapter must be exposed to the OS as a gamepad).
- **No item system exists.**

---

## 3. Architecture

```
            ┌──────────────── SIMULATION CORE (engine-only, no DOM/canvas) ────────────────┐
            │  fighters[]  ·  physics step  ·  collision (spatial broad-phase)  ·  FFA rules │
            └───────────────────────────────────────────────────────────────────────────────┘
PHASE 1 (this doc):   local input (GC + CPUs) → sim core (gameTick) → dynamic-zoom render
PHASE 2 (future):     same sim core runs on a server; clients send input, render snapshots
```

**Guiding principle:** separate the **simulation** (pure state transformation, no rendering/DOM) from **rendering** and **input**. MeleeLight already roughly splits `gameTick` (sim) from `renderTick` (render); Phase 1 hardens that boundary so the sim can later run headless on a server.

### Components (each independently understandable/testable)

| Unit | Responsibility | Depends on |
|---|---|---|
| **Sim core** | Advance `fighters[]` one tick: physics, collision, FFA rules. No rendering. | physics/, FFA rules, spawn config |
| **Spawn manager** | Build `fighters[]` from a match config (count, characters, human-vs-CPU per slot, spawn positions). | character defs, player factory |
| **FFA rules** | Per-fighter stocks; mark eliminated at 0; detect last-survivor → round end. | sim core state |
| **Broad-phase collision** | Spatial grid so hit/ECB checks are not O(n²) across 100 fighters. | physics hitDetection |
| **Dynamic-zoom camera** | Compute view (center + zoom) from active fighters' bounding box, smoothed/clamped. | sim core state, stage bounds |
| **Renderer + culling** | Draw stage + only on-screen fighters; HUD. | camera, render.js |
| **Input adapter** | Map local GC controller (and keyboard) to the human fighter; CPUs driven by `ai.js`. | gamepad subsystem, ai.js |

---

## 4. Phase 1 detailed design

### 4.1 N-fighter refactor (foundational — do first)
Generalize the fixed 4-port model to an arbitrary fighter count.
- Replace the hardcoded `if (ports < 4)` / fixed-length `playerType=[-1,-1,-1,-1]` with a dynamic `fighters[]` (length = match size, e.g. 100). Keep the existing per-fighter object shape (so physics/render keep working) — change only the *container and caps*.
- Audit every site that assumes ≤4 (loops over `ports`, `activePorts`, render of 4 HUD slots, input port mapping) and generalize to `fighters.length`.
- One **human** fighter (GC controller) + the rest **CPU** (`ai.js`). Match config decides the split.
- **Acceptance:** can spawn N fighters (N configurable, target 100) that all move/collide correctly.

### 4.2 FFA last-man-standing rules
- Each fighter starts with **configurable stocks** (default **1** for fast 100-man rounds; tunable).
- On losing last stock → fighter is **eliminated** (removed from active simulation, not respawned).
- Round ends when **one** active fighter remains → that fighter wins; show result; return to setup.
- No teams, no friendly fire rules — everyone hits everyone (reuse existing hit detection; just don't filter by port/team).

### 4.3 Dynamic-zoom camera
- Each frame, compute the **bounding box** of a relevant fighter set (start simple: *all* living fighters; refine to "human + nearby cluster" if it zooms out too far).
- Derive camera center (box center) and zoom (fit box + margin), **clamped** to min/max zoom and to stage bounds, and **smoothed** (lerp toward target to avoid jitter).
- Keep the human's fighter weighted/always-in-frame so the player never loses themselves.

### 4.4 Performance (the make-or-break)
- **Broad-phase collision:** insert fighters into a uniform **spatial grid**; only test hit/ECB pairs within neighboring cells. Avoids the 100²≈10k pair checks/frame the naive loop would do.
- **Render culling:** skip drawing fighters outside the camera view (sim still runs them).
- **Instrumentation:** on-screen counters for **render fps** and **sim-time-per-tick (ms)**, plus fighter count. This is how we *measure* the Phase 2 feasibility number.
- **Target:** ~100 fighters at a stable 60 fps on the author's PC. If sim-per-tick approaches the 16.6 ms budget, profile hotspots (collision, AI) before adding features.

### 4.5 Input
- **Human:** reuse the existing gamepad subsystem unchanged — GC controller via the browser Gamepad API, using `gamecubeCardinals` calibration. Falls back to keyboard.
- **CPUs:** driven by existing `src/main/ai.js`. (Confirm during implementation how well `ai.js` scales to ~99 instances; if it's a CPU hotspot, simplify/throttle CPU decision frequency — e.g., re-decide every few frames rather than every frame.)

### 4.6 Roster, stage, HUD
- **Roster:** existing 5 characters. Random or round-robin assignment across the 100.
- **Stage:** one existing larger stage (e.g. Final Destination) so the swarm has room; no new stage art.
- **HUD:** the 4-slot stock/percent overlay (`renderOverlay`/`lostStockQueue`) does not scale to 100. Replace with: **fighters-remaining counter** + **the human's own stock/percent**. (Full per-fighter HUD is neither needed nor readable.)

---

## 5. Data flow (Phase 1)

```
local input (GC controller → gamepad subsystem)  ─┐
CPU decisions (ai.js, throttled)                 ─┤→ gameTick(): physics → broad-phase collision
                                                  │            → FFA rules (stocks/elimination)
                                                  └→ camera.update(fighters)
                                                     renderTick(): cull → draw stage + visible fighters + HUD
```

---

## 6. Build / toolchain prerequisite
MeleeLight is from 2023 with a Node 8 engine pin and old Webpack/Babel/Flow. **Before any feature work**, get the fork **building and running locally** on a current Node (update/replace the toolchain as needed). This is its own first task and a real risk (see below).

---

## 7. Risks
1. **Simulation cost** — can one thread sim 100 fighters @ 60 fps? *Mitigation:* this whole phase measures it; broad-phase + AI throttling are the levers. (Also the gating question for Phase 2.)
2. **Old toolchain** — Node 8 / old Webpack may not build on a modern machine. *Mitigation:* treat "get it building" as task #1; budget time for dependency upgrades.
3. **Visual readability** — 100 fighters may be soup. *Mitigation:* dynamic-zoom + a highlight/outline on the human's fighter; tune later.
4. **CPU AI scaling** — `ai.js` × ~99 may dominate frame time. *Mitigation:* throttle CPU decision frequency; profile.

---

## 8. Future work (NOT in this phase)
- **Phase 2 — Online (100 humans):** the Phase-1 sim core runs authoritatively on a server @60Hz; clients send packed inputs; server broadcasts packed full-state snapshots (~1.4 KB, all fighters) @ ~20Hz to everyone (no interest management); clients **predict** their own fighter and **interpolate** others. Transport: WebRTC DataChannel. Host on a bandwidth-free provider (Oracle free tier / Hetzner). Est. cost ~$0 to start, ~$20–50/mo if persistent.
- **Phase 2 — Lobby & rooms:** a **room** = one match instance. **Create room** is permission-gated (initially only the author, via an **admin token** — no full accounts yet). **Join** is open via room code / open-room list. Flow: host creates → players join (≤~100) → host starts → FFA → back to room lobby.
- **Phase 1.5 — Items:** build an item system (spawn, item physics, pickup/throw/use, effects) — none exists in MeleeLight today. Networking items is trivial (more entities in the broadcast); building them is the cost.
