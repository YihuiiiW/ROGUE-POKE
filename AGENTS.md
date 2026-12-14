# AGENTS.md — Hoenn Pocket RPG

This document describes the architecture, conventions, and known fragile areas of **Hoenn Pocket RPG** so future changes remain consistent and safe.

---

## 1. Repository & Build Layout

- **Single-file runtime (`index.html`)**: The entire playable application—CSS (`<style>`), DOM/HUD markup, game data, engine, renderer, audio, UI controller, and headless balance simulator—lives inside `index.html` (12,121 lines) inside a single `'use strict'` IIFE.
- **Unused Vite/React scaffold**: `src/main.tsx`, `src/App.tsx`, `src/index.css`, and `vite.config.ts` exist from the project template, **but `index.html` does not mount `src/main.tsx`**. Editing files in `src/` has no effect on the running game unless `index.html` is refactored to import them.
- **Scripts (`package.json`)**:
  - `npm run dev` — Starts Vite dev server on port `3000`.
  - `npm run build` — Builds production bundle into `dist/` from `index.html`.
  - `npm run lint` — Runs `tsc --noEmit` (covers TypeScript files in `src/` / `vite.config.ts`, **not** the inline `<script>` in `index.html`).
- **Keep `index.html` self-contained** unless explicitly tasked with modularizing it. Follow the existing `/* === SECTION === */` banner organization inside `<script>`:
  1. `=== DATA ===` (`CONFIG`, `TUNING`, `STATES`, `TYPE_COLORS`, `TYPE_CHART`, `MOVES`, `NATURES`, `ABILITIES`, `HELD_ITEMS`, `RELICS`, `SPECIES`, `SPECIES_RARITY`, `ITEMS`, `GYM_LEADERS`, `ELITE_FOUR`, `CHAMPION`, `RIVALS`, `TRAINER_ARCHETYPES`, `META_UPGRADE_DEFS`, `ROUTE_TYPES`, `STAGE_TEMPLATES`, `GYM_PUZZLE_CONFIG`, `ELITE_ARENAS`, `MINI_EVENTS`)
  2. `=== META ===` (`MetaStore`)
  3. `=== STATE ===` (Pokemon instantiation, stats, evolution, stage metadata)
  4. `=== AUDIO ===` (`SoundFX`)
  5. `3. MODULAR SPRITE SYSTEM` (`SPRITES`, `BIOMES`, `SpriteGenerator`)
  6. `=== MAP ===` (`applyLevelProgressGain`, `TILE_LEGEND`, `Overworld`)
  7. `=== RENDER ===` (`Renderer`)
  8. `=== BATTLE ===` (`BattleEngine`)
  9. `=== UI ===` (`UI`)
  10. `=== INPUT & GAME ===` (`InputHandler`, `game`, `simulateRuns`, `loop`)

---

## 2. Architecture & Core Conventions

### 2.1 Game Loop (`loop(now)`)
- Driven by `requestAnimationFrame(loop)` with clamped delta time: `const dt = Math.min(50, now - lastTime)`.
- **Transitions**: When `game.transition.active` is `true`, `game.transition.progress` advances across `'out'` -> `onMidpoint()` -> `'in'` (200ms fade). Gameplay `update()` calls are paused during transitions, though rendering and `UI.sync()` continue.
- **Active update**:
  - `STATES.OVERWORLD` updates `game.overworld.update(dt, input)` **only when `!UI.modalMode`**.
  - `STATES.BATTLE` updates `game.battle.update(dt)` (note: `UI.modalMode` does not pause `BattleEngine.update`, though `ACTION_MENU` awaits user input).
- **Render & Sync**: Every frame calls `renderer.clear()`, the state-specific render method (`renderDraftScene`, `renderOverworld`, or `renderBattle`), `renderer.renderTransition(game.transition)`, and finally `UI.sync()`.

### 2.2 State Management
- **Top-level state (`game.state`)**: Controlled by frozen `STATES` enum:
  - `STARTER_DRAFT`: Stage 1 starter pick or intermission recruit draft (`game.draft`).
  - `OVERWORLD`: Tile-based exploration (`game.overworld`).
  - `BATTLE`: 1v1–3v3 triple battle (`game.battle`).
  - `INTERMISSION`: Between-stage Shop / Route Choice modals.
  - `RUN_OVER`: Defeat summary (`runSummaryModal`), Hall of Fame (`victoryModal`), or locked `metaModal`.
- **Modal layer (`UI.modalMode`)**: Tracks which `.modal-backdrop` is open (`null`, `'party_ow'`, `'party_battle'`, `'party_replace'`, `'bag'`, `'shop'`, `'meta'`, `'move_learn'`, `'trainer_intro'`, `'victory'`, `'route'`, `'event'`, `'relic'`, `'pokedex'`, `'settings'`, `'run_summary'`). Always open/close modals through `UI.open*` and `UI.closeModals()`.
- **Persistent Meta (`MetaStore`)**: Stored in `localStorage` under `CONFIG.SAVE_KEY` (`'hoenn_roguelike_meta_v1'`). Includes `playerXp`, `bestStage`, `runsCleared`, `championUnlocked`, `selectedDifficulty`, `upgrades`, `settings`, `pokedex` (`seen`, `drafted`, `milestonesClaimed`), and `achievements`. Any new fields added to `MetaStore.data` must be safely merged in `MetaStore.load()` for backwards compatibility.
- **Run-scoped state**: Reset inside `game.startNewRun()` (`runBuffs`, `party`, `badges`, `bag`, `heldBag`, `relics`, `safetyNetUsed`, `abilityRerollsLeft`, `natureRerollsLeft`, `cardRerollsLeft`, `stagesSinceBoss`, `rival`, `battlesWon`, `kosScored`, `runItemsUsed`, `runPlayerXp`, etc.).
- **Tuning centralization**: Place all balance numbers, XP/level curves, item values, relic bonuses, and AI probabilities in `TUNING`. Both `BattleEngine` and `window.simulateRuns` must read from `TUNING`.

### 2.3 Battle Engine (`BattleEngine`) & Step Queue
- **Triple Battle Slots**: `playerSlots` and `enemySlots` are 3-element arrays (`[0..2]`) storing party indices or `null`.
- **Sub-states**: `INTRO` -> `ACTION_MENU` (per alive player slot via `planSlots` / `turnCursor`) -> `MOVE_MENU` -> `TARGET_MENU` (skipped for `spread` moves or 1 alive foe) -> `EXEC_QUEUE` / `DIALOGUE_WAIT`.
- **Step Queue**: Turn animations, waits, messages, and move learning run through `this.stepQueue` processed by `nextStep()`.
  - Action callbacks push follow-up steps to the front via `prependSteps(...)`.
  - **Convention**: Never set `this.battleEnded = true` in an `action` step *before* a final `message` step, because `nextStep()` aborts immediately at `if (this.battleEnded) return;` before displaying queued messages or invoking `onDone`. Set `battleEnded = true` inside the final `onDone` callback (as `buildDefeatSteps()` does).
- **Turn Order (`resolveTurn`)**:
  1. Swaps (sorted by effective speed descending).
  2. Bag items.
  3. Attacks (`runNextAttack` re-sorts remaining attacks before each hit by: move `prio` -> `quickClaw` -> `getEffectiveSpeed` -> `tieRand`).
  4. End-of-turn abilities (`Speed Boost`, `Shed Skin`), `BRN` chip damage, `Leftovers`, faint processing, and vacant slot replacements.
- **Headless Simulator (`window.simulateRuns`)**: Any changes to damage formulas, `RELICS`, `ABILITIES`, `HELD_ITEMS`, or `TUNING` should be mirrored in `simulateRuns` so balance telemetry remains valid.

### 2.4 Overworld & Map Generation (`Overworld`)
- **Grid**: `18 x 13` tiles (`CONFIG.MAP_COLS x CONFIG.MAP_ROWS`) at `16 x 16` px (`CONFIG.TILE_SIZE`). Tile behaviors are declared in `TILE_LEGEND`.
- **Stage Types**:
  - Stages `3, 6, 9, 12, 15, 18, 21, 24`: Gym Leader stages (`GYM_LEADERS` + `GYM_PUZZLE_CONFIG`).
  - Stages `25–28`: Elite Four (`ELITE_FOUR` + `ELITE_ARENAS`).
  - Stage `29`: Champion (`CHAMPION` + `ELITE_ARENAS[29]`).
  - All other stages: Pick one of 8 `STAGE_TEMPLATES` paired with `ROUTE_TYPES` (`standard`, `challenge`, `rest`, `event`).
- **Solvability & Reset**: `ensureSolvable()` validates reachability from `spawn` to mandatory NPCs and `exitPos`, carving fallback tiles if blocked. `savePuzzleSnapshot()` / `resetPuzzle()` (`R` key or HUD button) restores boulder, key, and map tile states.

### 2.5 Input Handling (`InputHandler`)
- **Bindings**:
  - Directions: `ArrowUp/W`, `ArrowDown/S`, `ArrowLeft/A`, `ArrowRight/D` (tracked in `heldDirections` for continuous overworld movement; cleared on `window` `blur`).
  - `Confirm`: `KeyZ`, `Enter`, `Space`.
  - `Cancel`: `KeyX`, `Escape`, `Backspace`.
  - Shortcuts: `KeyM` (toggle sound), `KeyP` (party modal in Overworld), `KeyR` (reset puzzle in Overworld; reroll draft cards in `STARTER_DRAFT`).
- **Pointer/Click**: Canvas `pointerdown` scales client coordinates to the `240x160` logical canvas and dispatches to `game.handleCanvasClick(gx, gy)` (Draft Poké Balls, Overworld BFS click-to-move/interact, Battle `TARGET_MENU` sprite selection).
- **Modal gating**: `game.handleAction()` short-circuits when `this.transition.active || UI.modalMode` (with special-case handling for `trainer_intro`, `move_learn`, and `Cancel` closing non-locked modals).

### 2.6 Rendering & Sprites (`Renderer` & `SpriteGenerator`)
- **Logical Resolution**: `#gameCanvas` is fixed at `240 x 160` with `ctx.imageSmoothingEnabled = false` and CSS `image-rendering: pixelated`.
- **Coordinate Sync**: Slot anchor coordinates appear in **both** `Renderer.getBattleSlotPos(isEnemy, slotIdx)` and `BattleEngine.getSlotCoords(isEnemy, slotIdx)` — keep them identical if adjusting battle positioning.
- **Sprite Pipeline (`SpriteGenerator`)**:
  - Synchronous startup renders 16x16 pixel matrices (`SPRITES`) and 32x32 procedural Pokémon fallbacks (`renderProceduralPokemon`), plus 64x64 procedural trainer silhouettes.
  - Biome-tinted tile variants are lazily cached in `SpriteGenerator.biomeCache`.
  - External PNGs (`EMERALD_SPRITE_BASE` from PokeAPI and `TRAINER_SPRITE_BASE` from Pokémon Showdown) load asynchronously and replace cached canvases when `img.naturalWidth > 0`. Offline/blocked networks gracefully fall back to procedural canvases.
- **Performance Conventions**:
  - Pre-allocate particle ring buffers (`Overworld.dustPool`, `BattleEngine.vfxPool`) instead of per-frame object allocations.
  - Pre-bake static overlays (`Renderer.vignetteCanvas`, `Renderer.glowSprites`, `Renderer.darkCanvas`).

### 2.7 CSS Layout & `UI.sync()`
- **Shell**: `.app-shell` (`max-width: 1020px`) stacks `.top-bar`, `#relicBar`, `.viewport` (`aspect-ratio: 3 / 2`), and `.shortcut-bar`.
- **Viewport Overlays**: `#draftOverlay`, `#overworldOverlay`, and `#battleOverlay` are `.hud-overlay` layers (`position: absolute; inset: 0; pointer-events: none`) inside `.viewport`. Interactive children must carry `.interactive` (`pointer-events: auto`).
- **Modals**: `.modal-backdrop` overlays fill `.viewport` (`z-index: 20`), with `.modal-card` constrained to `max-height: 100%; overflow-y: auto`.
- **Accessibility**: `body.cb-mode` enables patterned HP tracks/bars, stronger tag borders, and `.cb-cue` effectiveness symbols (`▲`, `▼`, `✖`). Numeric counters use `.tabular` (`font-variant-numeric: tabular-nums`).
- **DOM Diffing in `UI.sync()`**: Because `UI.sync()` runs every `requestAnimationFrame`, any section that rebuilds child buttons (`renderDraftCards`, `renderRelicBar`, `enemyMiniParty`/`playerMiniParty`, `enemySlotCard*`/`playerSlotCard*`, `battleMoveGrid`, `battleTargetGrid`) **must** compare a dirty-check signature string (`last*Sig`) before mutating `innerHTML`—otherwise click handlers on child buttons will be destroyed mid-interaction.

---

## 3. Existing Bugs & Fragile Areas

1. **Planning-Time Bag Item Mutation + Cancel Exploit (`UI.renderBagContents` & `BattleEngine.handleInput`)**:
   - Clicking **Use** in the battle Bag modal immediately executes `game.useItem(...)` (consuming the item and mutating HP/status/level) before the turn resolves, rather than deferring to `resolveTurn`.
   - In multi-mon battles, if Slot 0 uses a Bag item (`kind: 'item'`) and the player presses `Cancel` (`Esc`/`X`) on Slot 1, `plannedPlayerActions.pop()` pops Slot 0's item action and allows Slot 0 to take another action in the same turn while keeping the already-applied item effect.
2. **Premature Level-Up / Evolution Mutation (`buildVictorySteps`)**:
   - `applyLevelProgressGain()` mutates `mon.level`, stats, `speciesId`, and sprite keys immediately when `buildVictorySteps()` constructs the steps—before `"Party EXP:"` or `"What? X evolved!"` messages are shown.
3. **Dead / Unimplemented Move Categories (`atk_up`, `def_down`)**:
   - `estimateDamageRange` and `simulateRuns` (`simPickBestMove`, `simHit`, `simScoreMoveVsFoe`) reference `cat === 'atk_up'` and `cat === 'def_down'`, but no move in `MOVES` uses them and `BattleEngine.buildAttackActionSteps` does not handle them (they would fall through to damage calculation with `power: 0`).
4. **Data & UI Text Mismatches**:
   - `ITEMS.potion.desc` says `"Restores 30 HP"`, whereas `TUNING.POTION_HEAL` is `35`.
   - `NATURES` maps several distinct Gen 3 names to identical 3-stat modifiers (e.g., `lonely`/`adamant`/`modest`/`mild` are all `+ATK/-DEF`) because Sp.Atk/Sp.Def are omitted.
   - `index.html` `<meta name="description">` still mentions `"30 Hoenn species"` despite ~100+ entries in `SPECIES`.
5. **Overworld Reachability & Puzzle Edge Cases (`Overworld`)**:
   - `getReachableSet(true)` (line 4219) omits `'R'`, `'D'`, `'g'`, and `'O'`, and `ensureSolvable()` only verifies `this.exitPos` and mandatory (`!optional`) NPCs. Optional NPCs (`rival`, `aid`), pickups, or mini-event entities (`lost_child`, `trapped_mon`, `chest`, `shrine`) can spawn behind locked doors, rocks, or holes.
   - `ensureSolvable()` treats `boulder` as unconditionally passable during ice/wind simulation, unlike runtime `isBlocked()`.
   - `resetPuzzle()` (`R` key) does not clear `player.moving`, `player.sliding`, `autoPath`, or `justWarped`, and preserves `done: true` on `cut_bush` interactables.
   - Opposing wind tiles (`>` facing `<`) or closed ice loops would cause infinite forced movement if introduced in a layout.
   - `computePathTo` (click-to-move) does not route across one-way ledges (`J`), warp pads (`1`/`2`), or switches (`w`), and only checks the first open cardinal neighbor when clicking an NPC or interactable.
6. **Shop & Modal Fragilities (`UI` & `InputHandler`)**:
   - `UI.renderShop()` calls `.toDataURL()` on `npc_merchant`, `npc_nurse`, and `npc_aid`. If `url` is ever added to those `SPRITES` entries, `SpriteGenerator.get()` will return an `HTMLImageElement` instead of a `<canvas>` and skip updating the shop portrait `src`.
   - `InputHandler` calls `e.preventDefault()` on `Enter` and `Space` globally, preventing keyboard activation of focused buttons inside modals where `handleAction` returns early. Only `Draft`, `Overworld`, `Battle`, and `TrainerIntro` have keyboard cursor navigation; other modals are pointer-only (except `Esc`/`X` to close).
   - `lastSlotSigs` do not include `colorBlind` state in their cache signatures, so toggling Colour-Blind Mode does not refresh already-cached battle slot cards until another field changes.
   - CSS `@media (max-width: 720px)` still targets `.status-card` (an obsolete class replaced by `.slot-card`), while `.dex-name` / `.dex-num` lack explicit CSS rules. At narrow widths (`~721–820px` or `<380px`), the 3-card `.slot-cards-row` in triple battles can crowd the viewport.
7. **`simulateRuns` Drift**:
   - `recalcPokemonStats` inside `applyLevelProgressGain` reads live `game.relics` / `MetaStore` rather than the simulator's `relics` Set (mitigated by `simApplyMonStats` re-running on level-up/evolution).
   - `simulateRuns` breaks speed ties with `swift_boots` and avoids PP deduction (`Struggle` fallback), whereas `BattleEngine.resolveTurn` uses `tieRand` without `swift_boots` tiebreaking.
