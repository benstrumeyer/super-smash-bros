# 100-Man MeleeLight — Phase 1 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fork MeleeLight and make ~100 fighters (1 human on a GameCube controller + ~99 CPUs) fight a free-for-all, last-fighter-standing match in one arena at a stable 60 fps.

**Architecture:** Keep MeleeLight's existing per-fighter `player[]` objects, physics, AI (`runAI`), and render pipeline. Remove the hardcoded 4-player cap so the match arrays scale to N. Add four self-contained modules — FFA rules, spatial-hash broad-phase, dynamic-zoom camera, perf instrumentation — each unit-tested in isolation, then wired into the existing loop (`gameTick`) and renderer.

**Tech Stack:** JavaScript (ES6 modules, existing Webpack/Babel build), **Vitest** for unit tests (new), existing browser Gamepad API for GC input.

**Spec:** `docs/superpowers/specs/2026-06-03-100man-meleelight-design.md`

**Grounded code references (verified in `schmooblidon/meleelight`):**
- Loop: `gameTick(oldInputBuffers)` `src/main/main.js:909`; per-fighter `update(i, inputBuffers)` `:888` (CPU = `playerType[i]===1` → `runAI(i)`); render via `renderTick` `:1154`.
- Match start: `startGame()` `:1307` loops `for (n=0;n<4;n++)`; `buildPlayerObject(i)` `:1283` → `player[i] = new playerObject(characterSelections[i], startingPoint[i], startingFace[i])`; `player[i].difficulty = cpuDifficulty[i]`; `versusMode` sets `player[n].stocks = 1`.
- 4-cap arrays: `playerType=[-1,-1,-1,-1]` `:107`, `cpuDifficulty=[3,3,3,3]` `:109`, `ports` `:111`, `input=[nullInputs()×4]` in `gameTick` `:913`.
- Camera transform (render): fighters drawn at `pos.x*activeStage.scale + activeStage.offset[0]`, `pos.y*-activeStage.scale + activeStage.offset[1]` (`src/main/render.js:73-74`).

---

## File Structure

| File | Responsibility | New/Modify |
|---|---|---|
| `src/main/ffaRules.js` | Pure: given fighters' stocks, compute eliminations + winner | **New** |
| `src/main/spatialHash.js` | Pure: bucket fighters into a grid, yield candidate collision pairs | **New** |
| `src/main/camera.js` | Pure: compute `{scale, offsetX, offsetY}` from a fighter bounding box | **New** |
| `src/main/perfHud.js` | Render fps + sim-ms + fighters-remaining overlay | **New** |
| `src/main/hundredManSetup.js` | Build the N-fighter match config arrays and start the match | **New** |
| `src/main/main.js` | Remove 4-caps in `gameTick`/`startGame`; call camera, FFA, instrumentation | Modify |
| `src/main/render.js` | Use camera output for `activeStage.scale/offset`; cull off-screen fighters | Modify |
| `package.json` | Add Vitest + modern build deps | Modify |

---

## Task 1: Fork the repo and get it building on a modern machine

**Files:** repo root (toolchain).

- [ ] **Step 1: Fork and clone**

```bash
gh repo fork schmooblidon/meleelight --clone --fork-name=hundred-man-melee
cd hundred-man-melee
```

- [ ] **Step 2: Try the existing build, capture the failure**

```bash
node --version   # record it
npm install 2>&1 | tee /tmp/install.log
```
Expected: likely FAILS (engine pins Node `8.9.1`; old `uws`/`electron-rebuild`). Record the exact errors.

- [ ] **Step 3: Unpin Node and drop native/Electron-only deps blocking the web build**

In `package.json`: remove the `"engines"` block; remove `"rebuild"` script and the `uws`/`electron-rebuild` devDependencies (Electron desktop build is out of scope — we target the browser bundle only). Keep `howler`, `jquery`, webpack/babel.

- [ ] **Step 4: Install and build the web bundle**

```bash
npm install
npm run build      # webpack build.config.js
```
Expected: a built bundle in `dist/`. Fix remaining build breaks (Babel/loader version bumps) until it builds. Do NOT change game logic in this task.

- [ ] **Step 5: Run it and confirm a normal match works**

```bash
npm run serve      # node app.js (Express static server)
```
Open the served URL; start a normal 1v1 vs a CPU; confirm it plays. This is the baseline.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "build: get MeleeLight building/running on modern Node (web only)"
```

---

## Task 2: Add a unit-test runner (Vitest)

**Files:** Modify `package.json`; Create `vitest.config.js`.

- [ ] **Step 1: Install Vitest**

```bash
npm install -D vitest
```

- [ ] **Step 2: Add config and script**

Create `vitest.config.js`:
```js
import { defineConfig } from "vitest/config";
export default defineConfig({ test: { environment: "node", include: ["src/**/*.test.js"] } });
```
Add to `package.json` scripts: `"test": "vitest run"`, `"test:watch": "vitest"`.

- [ ] **Step 3: Sanity test**

Create `src/main/_smoke.test.js`:
```js
import { test, expect } from "vitest";
test("vitest runs", () => { expect(1 + 1).toBe(2); });
```

- [ ] **Step 4: Run**

Run: `npm test`
Expected: PASS (1 test).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "test: add Vitest runner"
```

---

## Task 3: FFA rules module (stocks → eliminations → winner)

**Files:** Create `src/main/ffaRules.js`, `src/main/ffaRules.test.js`.

- [ ] **Step 1: Write the failing test**

```js
// src/main/ffaRules.test.js
import { test, expect } from "vitest";
import { resolveFFA } from "./ffaRules.js";

const f = (stocks, alive = true) => ({ stocks, alive });

test("marks a fighter eliminated when stocks hit 0", () => {
  const fighters = [f(1), f(0), f(2)];
  const r = resolveFFA(fighters);
  expect(r.newlyEliminated).toEqual([1]);
  expect(fighters[1].alive).toBe(false);
});

test("no winner while 2+ alive", () => {
  expect(resolveFFA([f(1), f(1)]).winner).toBe(null);
});

test("declares winner when exactly one alive remains", () => {
  const fighters = [f(2), f(0), f(0)];
  const r = resolveFFA(fighters);
  expect(r.winner).toBe(0);
  expect(r.over).toBe(true);
});

test("already-dead fighters are not re-reported", () => {
  const fighters = [f(1), f(0, false)];
  expect(resolveFFA(fighters).newlyEliminated).toEqual([]);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/main/ffaRules.test.js`
Expected: FAIL ("resolveFFA is not a function").

- [ ] **Step 3: Write minimal implementation**

```js
// src/main/ffaRules.js
// Pure FFA resolver. `fighters` is an array of objects with {stocks, alive}.
// Mutates `alive` to false on elimination; returns indices newly eliminated,
// the winner index (or null), and whether the match is over.
export function resolveFFA(fighters) {
  const newlyEliminated = [];
  for (let i = 0; i < fighters.length; i++) {
    const fighter = fighters[i];
    if (fighter.alive && fighter.stocks <= 0) {
      fighter.alive = false;
      newlyEliminated.push(i);
    }
  }
  const aliveIndices = [];
  for (let i = 0; i < fighters.length; i++) {
    if (fighters[i].alive) aliveIndices.push(i);
  }
  const winner = aliveIndices.length === 1 ? aliveIndices[0] : null;
  return { newlyEliminated, winner, over: aliveIndices.length <= 1 };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run src/main/ffaRules.test.js`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/main/ffaRules.js src/main/ffaRules.test.js
git commit -m "feat: FFA stock/elimination/winner resolver"
```

---

## Task 4: Spatial-hash broad-phase (so collision isn't O(n²))

**Files:** Create `src/main/spatialHash.js`, `src/main/spatialHash.test.js`.

- [ ] **Step 1: Write the failing test**

```js
// src/main/spatialHash.test.js
import { test, expect } from "vitest";
import { candidatePairs } from "./spatialHash.js";

// point(x,y) with a radius the hash uses to size buckets
const p = (x, y) => ({ x, y });

test("near fighters are returned as a candidate pair", () => {
  const pts = [p(0, 0), p(5, 5), p(1000, 1000)];
  const pairs = candidatePairs(pts, 50); // cellSize 50
  expect(pairs).toContainEqual([0, 1]);
});

test("far fighters are NOT paired", () => {
  const pts = [p(0, 0), p(1000, 1000)];
  expect(candidatePairs(pts, 50)).toEqual([]);
});

test("each near pair appears exactly once", () => {
  const pts = [p(0, 0), p(1, 1), p(2, 2)];
  const pairs = candidatePairs(pts, 50);
  const key = (a) => a.join(",");
  expect(new Set(pairs.map(key)).size).toBe(pairs.length);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/main/spatialHash.test.js`
Expected: FAIL ("candidatePairs is not a function").

- [ ] **Step 3: Write minimal implementation**

```js
// src/main/spatialHash.js
// Uniform-grid broad phase. Returns unique [i,j] index pairs whose points fall
// in the same or neighbouring cells. Replaces the naive all-vs-all loop.
export function candidatePairs(points, cellSize) {
  const buckets = new Map();
  const key = (cx, cy) => cx + "," + cy;
  for (let i = 0; i < points.length; i++) {
    const cx = Math.floor(points[i].x / cellSize);
    const cy = Math.floor(points[i].y / cellSize);
    const k = key(cx, cy);
    if (!buckets.has(k)) buckets.set(k, []);
    buckets.get(k).push(i);
  }
  const pairs = [];
  const seen = new Set();
  const addPair = (a, b) => {
    const lo = Math.min(a, b), hi = Math.max(a, b);
    const pk = lo + "," + hi;
    if (lo !== hi && !seen.has(pk)) { seen.add(pk); pairs.push([lo, hi]); }
  };
  for (let i = 0; i < points.length; i++) {
    const cx = Math.floor(points[i].x / cellSize);
    const cy = Math.floor(points[i].y / cellSize);
    for (let dx = -1; dx <= 1; dx++) {
      for (let dy = -1; dy <= 1; dy++) {
        const neighbours = buckets.get(key(cx + dx, cy + dy));
        if (!neighbours) continue;
        for (const j of neighbours) if (j !== i) addPair(i, j);
      }
    }
  }
  return pairs;
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run src/main/spatialHash.test.js`
Expected: PASS (3 tests).

- [ ] **Step 5: Commit**

```bash
git add src/main/spatialHash.js src/main/spatialHash.test.js
git commit -m "feat: spatial-hash broad phase for collision candidate pairs"
```

> **Integration note (done in Task 8 after the match runs):** in the hit-detection loop, build `points` from `player[i].phys.pos`, call `candidatePairs(points, cellSize)` (cellSize ≈ widest hitbox reach), and run the existing pairwise hit check only on returned pairs instead of all-vs-all.

---

## Task 5: Dynamic-zoom camera module

**Files:** Create `src/main/camera.js`, `src/main/camera.test.js`.

- [ ] **Step 1: Write the failing test**

```js
// src/main/camera.test.js
import { test, expect } from "vitest";
import { computeCamera } from "./camera.js";

const opts = { screenW: 800, screenH: 600, margin: 1.2, minScale: 1, maxScale: 8 };

test("centres on the midpoint of the fighters", () => {
  const cam = computeCamera([{ x: -10, y: 0 }, { x: 10, y: 0 }], opts);
  // world x=0 should map to screen centre (offsetX = screenW/2)
  expect(cam.offsetX).toBeCloseTo(400, 0);
});

test("clamps zoom to maxScale when fighters are tight", () => {
  const cam = computeCamera([{ x: 0, y: 0 }, { x: 0.01, y: 0 }], opts);
  expect(cam.scale).toBe(8);
});

test("zooms out (smaller scale) as the spread grows", () => {
  const tight = computeCamera([{ x: -10, y: 0 }, { x: 10, y: 0 }], opts).scale;
  const wide = computeCamera([{ x: -400, y: 0 }, { x: 400, y: 0 }], opts).scale;
  expect(wide).toBeLessThan(tight);
});

test("never returns scale below minScale", () => {
  const cam = computeCamera([{ x: -1e6, y: 0 }, { x: 1e6, y: 0 }], opts);
  expect(cam.scale).toBeGreaterThanOrEqual(1);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npx vitest run src/main/camera.test.js`
Expected: FAIL ("computeCamera is not a function").

- [ ] **Step 3: Write minimal implementation**

```js
// src/main/camera.js
// Pure camera solve. Given living fighters' world positions, returns the
// render transform { scale, offsetX, offsetY } MeleeLight's renderer already
// consumes as activeStage.scale / activeStage.offset[0..1].
// World→screen: sx = x*scale + offsetX ;  sy = y*(-scale) + offsetY
export function computeCamera(positions, opts) {
  const { screenW, screenH, margin, minScale, maxScale } = opts;
  let minX = Infinity, maxX = -Infinity, minY = Infinity, maxY = -Infinity;
  for (const p of positions) {
    if (p.x < minX) minX = p.x; if (p.x > maxX) maxX = p.x;
    if (p.y < minY) minY = p.y; if (p.y > maxY) maxY = p.y;
  }
  const spanX = Math.max(1e-3, (maxX - minX) * margin);
  const spanY = Math.max(1e-3, (maxY - minY) * margin);
  const scaleX = screenW / spanX;
  const scaleY = screenH / spanY;
  let scale = Math.min(scaleX, scaleY);
  scale = Math.max(minScale, Math.min(maxScale, scale));
  const cx = (minX + maxX) / 2;
  const cy = (minY + maxY) / 2;
  const offsetX = screenW / 2 - cx * scale;
  const offsetY = screenH / 2 + cy * scale; // +cy*scale because screen-y is negated
  return { scale, offsetX, offsetY };
}

// Frame-rate-independent smoothing toward a target camera, to avoid jitter.
export function smoothCamera(current, target, alpha) {
  return {
    scale: current.scale + (target.scale - current.scale) * alpha,
    offsetX: current.offsetX + (target.offsetX - current.offsetX) * alpha,
    offsetY: current.offsetY + (target.offsetY - current.offsetY) * alpha,
  };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npx vitest run src/main/camera.test.js`
Expected: PASS (4 tests).

- [ ] **Step 5: Commit**

```bash
git add src/main/camera.js src/main/camera.test.js
git commit -m "feat: dynamic-zoom camera solver + smoothing"
```

---

## Task 6: N-fighter match setup (spawn 1 human + N CPUs)

**Files:** Create `src/main/hundredManSetup.js`; Modify `src/main/main.js` (`startGame` loop cap).

- [ ] **Step 1: Confirm the character-id and start-position formats**

Read how `characterSelections[i]`, `startingPoint[i]`, `startingFace[i]` are set in `src/menus/css.js` (the character-select menu) and consumed in `buildPlayerObject` (`main.js:1283`). Record: the exact character identifier values (e.g. the strings/enums for Fox/Falco/Falcon/Marth/Puff) and whether `startingPoint[i]` is a `Vec2D {x,y}`. (No code change in this step.)

- [ ] **Step 2: Write the failing test for the config builder**

```js
// src/main/hundredManSetup.test.js
import { test, expect } from "vitest";
import { buildMatchConfig } from "./hundredManSetup.js";

test("builds N entries: one human, rest CPU", () => {
  const cfg = buildMatchConfig(100, ["Fox", "Falco"], { x: -100, y: 0 }, { x: 100, y: 0 });
  expect(cfg.playerType).toHaveLength(100);
  expect(cfg.playerType[0]).toBe(0);            // human
  expect(cfg.playerType.slice(1).every(t => t === 1)).toBe(true); // CPUs
  expect(cfg.characterSelections).toHaveLength(100);
  expect(cfg.startingPoint).toHaveLength(100);
});

test("spreads start positions across the given x-range", () => {
  const cfg = buildMatchConfig(10, ["Fox"], { x: -100, y: 0 }, { x: 100, y: 0 });
  const xs = cfg.startingPoint.map(p => p.x);
  expect(Math.min(...xs)).toBeGreaterThanOrEqual(-100);
  expect(Math.max(...xs)).toBeLessThanOrEqual(100);
  expect(new Set(xs).size).toBeGreaterThan(1); // not all stacked
});
```

- [ ] **Step 3: Run test to verify it fails**

Run: `npx vitest run src/main/hundredManSetup.test.js`
Expected: FAIL ("buildMatchConfig is not a function").

- [ ] **Step 4: Implement the config builder**

```js
// src/main/hundredManSetup.js
import { Vec2D } from "../main/util/Vec2D.js"; // confirm path in Step 1; fall back to {x,y} literals if unavailable

// Pure: produce the parallel arrays startGame() consumes, for `count` fighters:
// index 0 = human (playerType 0), the rest = CPU (playerType 1), characters
// round-robined from `roster`, start positions spread evenly between leftX..rightX.
export function buildMatchConfig(count, roster, leftPos, rightPos) {
  const characterSelections = [];
  const startingPoint = [];
  const startingFace = [];
  const playerType = [];
  const cpuDifficulty = [];
  for (let i = 0; i < count; i++) {
    characterSelections.push(roster[i % roster.length]);
    const t = count === 1 ? 0.5 : i / (count - 1);
    const x = leftPos.x + (rightPos.x - leftPos.x) * t;
    const y = leftPos.y + (rightPos.y - leftPos.y) * t;
    startingPoint.push({ x, y });
    startingFace.push(x < 0 ? 1 : -1);
    playerType.push(i === 0 ? 0 : 1);
    cpuDifficulty.push(3);
  }
  return { characterSelections, startingPoint, startingFace, playerType, cpuDifficulty };
}
```

- [ ] **Step 5: Run test to verify it passes**

Run: `npx vitest run src/main/hundredManSetup.test.js`
Expected: PASS (2 tests).

- [ ] **Step 6: Add the match starter that writes the globals and calls startGame**

Append to `src/main/hundredManSetup.js`:
```js
import {
  startGame, setCharacterSelections, setStartingPoint, setStartingFace,
} from "./main.js"; // confirm/setter-export names in Step 1; if these arrays are module-scoped, add setters in main.js

import * as main from "./main.js";

export function startHundredManMatch(count = 100, stage = 4 /* Final Destination */) {
  const roster = ["Fox", "Falco", "Captain Falcon", "Marth", "Jigglypuff"]; // use exact ids from Step 1
  const cfg = buildMatchConfig(count, roster, { x: -120, y: 0 }, { x: 120, y: 0 });
  // Write the parallel arrays main/startGame reads, then start:
  main.applyMatchConfig(cfg); // added in next step
  main.setStageSelect(stage); // confirm setter
  startGame();
}
```

- [ ] **Step 7: Make `main.js` accept an N-fighter config and uncap `startGame`**

In `src/main/main.js`:
1. Add an exported setter that overwrites the parallel arrays and `ports`:
```js
export function applyMatchConfig(cfg) {
  characterSelections.length = 0; characterSelections.push(...cfg.characterSelections);
  startingPoint.length = 0;       startingPoint.push(...cfg.startingPoint);
  startingFace.length = 0;        startingFace.push(...cfg.startingFace);
  playerType.length = 0;          playerType.push(...cfg.playerType);
  cpuDifficulty.length = 0;       cpuDifficulty.push(...cfg.cpuDifficulty);
  ports = cfg.playerType.length;
  versusMode = true;
}
```
   (If any of these are declared `const [...]`, change to `let`/keep `const` array and mutate via `.length=0;push(...)` as shown. `ports` is `let` — assignable.)
2. In `startGame()` (`:1315`), change `for (var n = 0; n < 4; n++)` → `for (var n = 0; n < ports; n++)`.

- [ ] **Step 8: Uncap the per-frame input array in `gameTick`**

In `gameTick` (`:913`), replace the fixed 4-length array
`let input = [nullInputs(), nullInputs(), nullInputs(), nullInputs()];`
with
```js
let input = [];
for (let p = 0; p < ports; p++) input.push(nullInputs());
```
(The VS-play branch already loops `for (i=0;i<ports;i++)` calling `update(i,...)`, so it scales once `input` and `ports` do.)

- [ ] **Step 9: Add a temporary dev trigger and validate in-browser**

Wire a key/button (dev-only) to `startHundredManMatch(20)` first. `npm run build && npm run serve`. Confirm 20 fighters spawn, the human (port 0) is GC-controllable, CPUs move and fight. Then try `startHundredManMatch(100)`.
Expected: 100 fighters spawn and brawl (may be slow/soup before Tasks 5/7/8 are wired — that's fine here; correctness first).

- [ ] **Step 10: Commit**

```bash
git add -A && git commit -m "feat: spawn N-fighter FFA match (uncap 4-player limit)"
```

---

## Task 7: Wire FFA resolution + camera + culling into the live loop

**Files:** Modify `src/main/main.js` (gameTick), `src/main/render.js`.

- [ ] **Step 1: Call the FFA resolver each tick**

In `gameTick`, in the `gameMode == 3` (Playing) branch, after the per-fighter `update(...)` loop, add:
```js
import { resolveFFA } from "./ffaRules.js";
// fighters view the resolver expects: {stocks, alive}
const ffa = resolveFFA(player.slice(0, ports).map(p => ({ stocks: p.stocks, alive: !p.dead })));
ffa.newlyEliminated.forEach(i => { player[i].dead = true; }); // mark; render skips dead
if (ffa.over) { /* set a winner banner + return to setup; reuse existing match-end path */ }
```
(Confirm MeleeLight's existing "out of stocks" flag name; if it already removes fighters, adapt `alive` to read that instead of a new `dead` field.)

- [ ] **Step 2: Drive the camera from living fighters**

In `gameTick` Playing branch (or just before render), compute and store the camera:
```js
import { computeCamera, smoothCamera } from "./camera.js";
const livePos = [];
for (let i = 0; i < ports; i++) if (!player[i].dead) livePos.push(player[i].phys.pos);
const target = computeCamera(livePos, { screenW: 1920, screenH: 1080, margin: 1.3, minScale: 1, maxScale: 4.5 });
window.__cam = smoothCamera(window.__cam || target, target, 0.15);
```

- [ ] **Step 3: Apply the camera in the renderer**

In `src/main/render.js`, where `activeStage.scale` and `activeStage.offset` are read for drawing (`:73-74` etc.), source them from the computed camera when a 100-man match is active:
```js
const cam = window.__cam;
const scale = cam ? cam.scale : activeStage.scale;
const offX  = cam ? cam.offsetX : activeStage.offset[0];
const offY  = cam ? cam.offsetY : activeStage.offset[1];
// replace activeStage.scale → scale, activeStage.offset[0] → offX, [1] → offY in the player-draw transform
```

- [ ] **Step 4: Cull off-screen fighters in render**

In the player-render loop, skip drawing when the screen position is outside the canvas (+ a margin):
```js
const sx = player[i].phys.pos.x * scale + offX;
const sy = player[i].phys.pos.y * -scale + offY;
if (sx < -100 || sx > canvasW + 100 || sy < -100 || sy > canvasH + 100) continue; // still simulated, not drawn
```

- [ ] **Step 5: Build, run, validate**

`npm run build && npm run serve`; run `startHundredManMatch(100)`. Expected: camera frames the swarm and zooms dynamically; eliminated fighters disappear; the match ends when one remains.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat: wire FFA end condition, dynamic-zoom camera, render culling"
```

---

## Task 8: Integrate spatial-hash into hit detection + performance instrumentation

**Files:** Modify `src/main/main.js` (or the hit-detection call site in `src/physics/hitDetection.js`); Create `src/main/perfHud.js`.

- [ ] **Step 1: Replace all-vs-all hit checks with broad-phase pairs**

At the hit-detection site that currently compares every fighter against every other, build points and use candidate pairs:
```js
import { candidatePairs } from "./spatialHash.js";
const points = [];
for (let i = 0; i < ports; i++) points.push(player[i].phys.pos);
const CELL = 30; // ~widest hitbox reach in world units; tune
for (const [i, j] of candidatePairs(points, CELL)) {
  // existing pairwise hit check between player[i] and player[j]
}
```
(If hit detection is currently structured as "each fighter vs each other fighter" inside `update`, refactor it to this single pass after the update loop.)

- [ ] **Step 2: Create the perf HUD**

```js
// src/main/perfHud.js
let lastT = 0, frames = 0, fps = 0;
export function drawPerfHud(ctx, simMs, fightersAlive, nowMs) {
  frames++;
  if (nowMs - lastT >= 500) { fps = Math.round((frames * 1000) / (nowMs - lastT)); frames = 0; lastT = nowMs; }
  ctx.save();
  ctx.font = "16px monospace"; ctx.fillStyle = "#0f0"; ctx.textAlign = "left";
  ctx.fillText(`fps ${fps}  sim ${simMs.toFixed(1)}ms  alive ${fightersAlive}`, 12, 22);
  ctx.restore();
}
```

- [ ] **Step 3: Measure sim time and draw the HUD**

In `gameTick`, wrap the Playing-branch sim work with `performance.now()` deltas to get `simMs`; store on `window.__simMs`. In `renderTick`/`renderOverlay`, call `drawPerfHud(ctx, window.__simMs || 0, aliveCount, performance.now())`.

- [ ] **Step 4: Validate the Phase-1 success criteria**

`npm run build && npm run serve`; run `startHundredManMatch(100)` on Final Destination.
Expected & RECORD:
- fps holds at/near 60 during peak chaos;
- `sim` ms per tick stays under ~16 ms (the Phase-2 server feasibility number);
- match resolves to a single winner;
- you control your fighter on the GC controller throughout.

If `sim` ms is over budget: profile; the usual suspects are CPU AI (throttle `runAI` to every Nth frame per fighter) and collision (raise/tune `CELL`).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "perf: broad-phase hit detection + fps/sim instrumentation; validate 100 fighters"
```

---

## Self-Review (completed)

- **Spec coverage:** N-fighter refactor (T6), FFA last-man-standing (T3+T7), dynamic-zoom camera (T5+T7), broad-phase + culling + perf target (T4+T7+T8), GC input reuse (T6 — uses existing gamepad layer untouched), toolchain bring-up (T1), instrumentation/success-criteria measurement (T8). Roster/stage = existing (T6). All spec sections map to tasks.
- **Out-of-scope honored:** no items, no netcode/lobby, no new characters. ✓
- **Placeholders:** new modules (T3/T4/T5/T6 builder, T8 HUD) have complete code + tests. Integration tasks (T6 steps 7-8, T7, T8 step 1) carry two explicit *confirm-against-source* steps (T6 S1 character-id/Vec2D format; T7 S1 existing out-of-stocks flag) — these are real unknowns in an unfamiliar file, flagged rather than fabricated.
- **Type consistency:** `resolveFFA` consumes `{stocks, alive}`; `computeCamera(positions, opts)`/`smoothCamera`; `candidatePairs(points, cellSize)`; `buildMatchConfig(count, roster, leftPos, rightPos)` → arrays consumed by `applyMatchConfig`. Names consistent across tasks.
```
