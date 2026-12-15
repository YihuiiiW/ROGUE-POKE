# AGENTS.md — Hoenn Pocket RPG

This document describes the architecture, conventions, and known fragile areas of **Hoenn Pocket RPG** so future changes remain consistent and safe.

---

## 1. Repository & Build Layout

- **Single-file runtime (`index.html`)**: The entire playable application—CSS (`<style>`), DOM/HUD markup, game data, engine, renderer, audio, UI controller, and headless balance simulator—lives inside `index.html` (13,716 lines) inside a single `'use strict'` IIFE.
- **Unused Vite/React scaffold**: `src/main.tsx`, `src/App.tsx`, `src/index.css`, and `vite.config.ts` exist from the project template, **but `index.html` does not mount `src/main.tsx`**. Editing files in `src/` has no effect on the running game unless `index.html` is refactored to import them.
- **Scripts (`package.json`)**:
  - `npm run dev` — Starts Vite dev server on port `3000`.
  - `npm run build` — Builds production bundle into `dist/` from `index.html`.
  - `npm run lint` — Runs `tsc --noEmit` (covers TypeScript files in `src/` / `vite.config.ts`, **not** the inline `<script>` in `index.html`; validate `index.html` JS with a Node `new Function(...)` check when editing `<script>`).
- **Keep `index.html` self-contained** unless explicitly tasked with modularizing it. Follow the existing `/* === SECTION === */` banner organization inside `<script>`:
  1. `=== DATA ===` (`CONFIG`, `TUNING`, `STATES`, `TYPE_COLORS`, `TYPE_ICONS`, `TYPE_CHART`, `MOVES`, `NATURES`, `ABILITIES`, `HELD_ITEMS`, `RELICS`, `SPECIES`, `SPECIES_RARITY`, `ITEMS`, `GYM_LEADERS`, `ELITE_FOUR`, `CHAMPION`, `RIVALS`, `TRAINER_ARCHETYPES`, `META_UPGRADE_DEFS`, `ROUTE_TYPES`, `STAGE_TEMPLATES`, `GYM_PUZZLE_CONFIG`, `ELITE_ARENAS`, `MINI_EVENTS`)
  2. `=== META ===` (`MetaStore`)
  3. `=== STATE ===` (Pokemon instantiation, stats, evolution, stage metadata)
  4. `=== AUDIO ===` (`SoundFX`)
  5. `3. MODULAR SPRITE SYSTEM` (`SPRITES`, `BIOMES`, `SpriteGenerator`)
  6. `=== MAP ===` (`applyLevelProgressGain`, `TILE_LEGEND`, `Overworld`)
  7. `=== RENDER ===` (`Renderer`)
  8. `=== BATTLE ===` (`BattleEngine`)
  9. `=== UI ===` (`UI`)
  10. `=== INPUT & GAME ===` (`InputHandler`, `game`, `loop`)
  11. `=== BALANCE SIMULATOR ===` (`window.simulateRuns`)

---

## 2. Architecture & Core Conventions

### 2.1 Game Loop (`loop(now)`)
- Driven by `requestAnimationFrame(loop)` with clamped delta time: `const dt = Math.min(50, now - lastTime)`.
- **Transitions**: When `game.transition.active` is `true`, `game.transition.progress` advances across `'out'` -> `onMidpoint()` -> `'in'` (200ms fade). Gameplay `update()` calls are paused during transitions, though rendering and `UI.sync()` continue.
- **Active update**:
  - `STATES.OVERWORLD` updates `game.overworld.update(dt, input)` **only when `!UI.modalMode`**.
  - `STATES.BATTLE` updates `game.battle.update(dt)` (note: `UI.modalMode` does not pause `BattleEngine.update`, though `CARD_MENU` and `DIALOGUE_WAIT` await user input).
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
- **Tuning centralization**: Place all balance numbers, XP/level curves, item values, relic bonuses, chain multipliers (`TUNING.CHAIN`), and AI probabilities in `TUNING`. Both `BattleEngine` and `window.simulateRuns` must read from `TUNING`.

### 2.3 Battle Engine (`BattleEngine`) & Step Queue
- **Triple Battle Slots**: `playerSlots` and `enemySlots` are 3-element arrays (`[0..2]`) storing party indices or `null`.
- **Sub-states**: `INTRO` -> `CARD_MENU` -> `EXEC_QUEUE` / `DIALOGUE_WAIT` (with `forcedSwitch` opening the party modal for KO replacements).
- **Move Card Deck & Draws (No PP)**:
  - PP has been removed. Each cycle builds a deck from active player Pokémon moves (`buildDeckFromActives()` / `buildSplitDraw()`): Draw 1 deals up to 6 cards (`Math.ceil(total / 2)` when <3 actives), and Draw 2 deals the remaining pool (`draw2Pool`) on the next turn.
  - Players queue `actionsRequired = Math.min(3, alivePlayerSlots)` actions via move cards (`pickHandCard`), swaps (`queuePlayerSwap`), or bag items (`queuePlayerBagAction`). One free `useMulligan()` per battle is available while the active deck has >6 cards.
  - Selecting a 2nd or 3rd move card for the same Pokémon sets `goLast = true`; `choice_band` restricts a slot to 1 card per turn (`getSlotMaxPicks`).
- **Single Round Target (`roundTargetSlot`)**:
  - Single-target player moves share one `roundTargetSlot` per round (preserved if alive, otherwise `getNextRightAliveEnemySlot`). Players cycle it with `Tab` (`cycleFocusedTarget`) or click enemy sprites / `#enemySlotCard*` (`setTargetSlot`). Mid-turn KOs automatically retarget in `resolveTurn`.
- **FGO-Inspired Card Chains (`evaluateChains` / `getChainPreview`)**:
  - Active only when `actionsRequired === 3` and all 3 queued actions are `'move'` cards.
  - Rules in `TUNING.CHAIN`: `distinct_types` (+15% DMG), `same_type` (+10% DMG), `same_pokemon` (+10% ATK/SPD/DEF on that Pokémon), `no_damage` (+10% Team DEF), and `distinct_pokemon` (+10% Crit). Applied in `estimateDamageRange`, `calculateDamage`, `getEffectiveSpeed`, and cleared on faint/switch-out.
- **Step Queue**: Turn animations, waits, messages, and move learning run through `this.stepQueue` processed by `nextStep()`.
  - Action callbacks push follow-up steps to the front via `prependSteps(...)`.
  - **Convention**: Never set `this.battleEnded = true` in an `action` step *before* a final `message` step, because `nextStep()` aborts immediately at `if (this.battleEnded) return;` before displaying queued messages or invoking `onDone`. Set `battleEnded = true` inside the final `onDone` callback (as `buildDefeatSteps()` does).
- **Turn Order (`resolveTurn`)**:
  1. Swaps (sorted by effective speed descending).
  2. Bag items (`queuePlayerBagAction` executes during resolution, not planning).
  3. Attacks (`runNextAttack` re-sorts remaining attacks before each hit by: `goLast` -> move `prio` -> `quickClaw` -> `getEffectiveSpeed` -> `planOrder` for player `goLast` ties -> `tieRand`). Tracks `playerFirstCardUsed` for `arcane_charm` (+10% first-card power).
  4. End-of-turn abilities (`Speed Boost`, `Shed Skin`), `BRN` chip damage, `Leftovers`, faint processing, and vacant slot replacements.
- **Headless Simulator (`window.simulateRuns`)**: Mirrors card draws (`simBuildSplitDraw`), chain-aware player bot (`simPickPlayerHandActions`), damage/chain/relic math, and enemy AI from `TUNING`.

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
  - Battle Card Hand (`CARD_MENU`): `Digit1–6` / `Numpad1–6` (`Card1`–`Card6`), `Tab` (`CycleTarget`).
  - Shortcuts: `KeyM` (toggle sound), `KeyP` (party modal in Overworld), `KeyR` (reset puzzle in Overworld; reroll draft cards in `STARTER_DRAFT`).
- **Pointer/Click**: Canvas `pointerdown` scales client coordinates to the `240x160` logical canvas and dispatches to `game.handleCanvasClick(gx, gy)` (Draft Poké Balls, Overworld BFS click-to-move/interact, Battle `CARD_MENU` enemy sprite `setTargetSlot`).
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

### 2.7 CSS Layout, Fanned Hand & `UI.sync()`
- **Shell**: `.app-shell` (`max-width: 1020px`) stacks `.top-bar`, `#relicBar`, `.viewport` (`aspect-ratio: 3 / 2`), and `.shortcut-bar`.
- **Viewport Overlays**: `#draftOverlay`, `#overworldOverlay`, and `#battleOverlay` are `.hud-overlay` layers (`position: absolute; inset: 0; pointer-events: none`) inside `.viewport`. Interactive children must carry `.interactive` (`pointer-events: auto`).
- **Battle Command Hand (`#battleHandPanel`)**:
  - Header shows `DRAW 1/2` (`ALL CARDS` when deck ≤ 6), action prompt (`aria-live="polite"`), live `#handQueuePills`, and `Target (Tab)` / `Undo (X)` / `Pick Card (Z)` (`Execute Turn (Z)`) controls.
  - `#battleHandGrid.hand-fan` renders up to 6 fanned cards on desktop using `UI.getFanCardGeometry()` and `UI.applyHandCardView()`, with centered `#handMulliganBtn` below and `.hand-utility-rail` (`BAG`, `SWAP`, `RUN`) on the right.
  - At `<= 720px`, `.hand-fan` switches to a horizontal `scroll-snap-type: x mandatory` carousel with auto-centering on `handCursor` changes.
  - `UI.getCardChainCompletionHint()` highlights cards that complete (`✦ CHAIN`) or extend (`✦ LINK`) 3-card chains; `#battleHandDiscardLayer` (`UI.triggerHandDiscardGhosts()`) handles draw/play/discard ghost transitions.
- **Modals**: `.modal-backdrop` overlays fill `.viewport` (`z-index: 20`), with `.modal-card` constrained to `max-height: 100%; overflow-y: auto`.
- **Accessibility**: `body.cb-mode` enables patterned HP tracks/bars, stronger tag/badge borders, and `.cb-cue` effectiveness symbols (`▲`, `▼`, `✖`). Numeric counters use `.tabular` (`font-variant-numeric: tabular-nums`), cards expose `aria-label`/`aria-pressed`/`aria-disabled`, and `@media (prefers-reduced-motion: reduce)` disables card deal/queue/discard animations.
- **DOM Diffing in `UI.sync()`**: Because `UI.sync()` runs every `requestAnimationFrame`, any section that updates child controls (`renderDraftCards`, `renderRelicBar`, `enemyMiniParty`/`playerMiniParty`, `enemySlotCard*`/`playerSlotCard*`, `#battleChainExecBar`, `#battleHandPanel`) **must** compare a dirty-check signature string (`last*Sig`) before mutating the DOM. For `#battleHandGrid`, cards are updated **in place** when `lastHandIds` order matches (`sameHandOrder`) so hover/focus states, CSS transitions, and animations are preserved.

---

## 3. Existing Bugs & Fragile Areas

1. **Premature Level-Up / Evolution Mutation (`buildVictorySteps`)**:
   - `applyLevelProgressGain()` mutates `mon.level`, stats, `speciesId`, and sprite keys immediately when `buildVictorySteps()` constructs the steps—before `"Party EXP:"` or `"What? X evolved!"` messages are shown.
2. **Dead / Unimplemented Move Categories (`atk_up`, `def_down`)**:
   - `estimateDamageRange`, `getMoveEffectLabel`, and `simulateRuns` (`simPickBestMove`, `simHit`, `simScoreMoveVsFoe`) reference `cat === 'atk_up'` and `cat === 'def_down'`, but no move in `MOVES` uses them and `BattleEngine.buildAttackActionSteps` does not handle them (they would fall through to damage calculation with `power: 0`).
3. **Data & Metadata Mismatches**:
   - `NATURES` maps several distinct Gen 3 names to identical 3-stat modifiers (e.g., `lonely`/`adamant`/`modest`/`mild` are all `+ATK/-DEF`) because Sp.Atk/Sp.Def are omitted.
   - `index.html` `<meta name="description">` and `og:description` still mention `"30 Hoenn species"` despite ~100+ entries in `SPECIES`.
4. **Overworld Reachability & Puzzle Edge Cases (`Overworld`)**:
   - `getReachableSet(true)` (line 4955) omits `'R'`, `'D'`, `'g'`, and `'O'`, and `ensureSolvable()` only verifies `this.exitPos` and mandatory (`!optional`) NPCs. Optional NPCs (`rival`, `aid`), pickups, or mini-event entities (`lost_child`, `trapped_mon`, `chest`, `shrine`) can spawn behind locked doors, rocks, or holes.
   - `ensureSolvable()` treats `boulder` as unconditionally passable during ice/wind simulation, unlike runtime `isBlocked()`.
   - `resetPuzzle()` (`R` key, line 5477) does not clear `player.moving`, `player.sliding`, `autoPath`, or `justWarped`, and preserves `done: true` on non-boulder/non-key interactables such as `cut_bush`.
   - Opposing wind tiles (`>` facing `<`) or closed ice loops would cause infinite forced movement if introduced in a layout.
   - `computePathTo` (click-to-move, line 5553) does not route across one-way ledges (`J`), warp pads (`1`/`2`), or switches (`w`), and only checks the first open cardinal neighbor when clicking an NPC or interactable.
5. **Modal, Input & CSS Fragilities (`UI` & `InputHandler`)**:
   - `InputHandler` calls `e.preventDefault()` on `Enter` and `Space` globally, preventing keyboard activation of focused buttons inside modals where `handleAction` returns early. Only `Draft`, `Overworld`, `Battle`, and `TrainerIntro` have keyboard cursor navigation; other modals are pointer-only (except `Esc`/`X` to close).
   - In `BattleEngine.handleInput` (`CARD_MENU`), `ArrowUp`/`ArrowDown` still toggles `handCursor ^ 3` (leftover from the old 2×3 grid) even though `#battleHandGrid` is now a 1D fanned row/carousel.
   - CSS `@media (max-width: 720px)` still targets `.status-card` (an obsolete class replaced by `.slot-card`), while `.dex-name` / `.dex-num` lack explicit CSS rules. At narrow widths (`~721–820px` or `<380px`), the 3-card `.slot-cards-row` in triple battles can crowd the viewport.
6. **`simulateRuns` Drift**:
   - `recalcPokemonStats` inside `applyLevelProgressGain` reads live `game.relics` / `MetaStore` rather than the simulator's `relics` Set (mitigated by `simApplyMonStats` re-running on level-up/evolution).
   - `simulateRuns` breaks speed ties with `swift_boots` (`a.isEnemy !== b.isEnemy`), whereas `BattleEngine.resolveTurn` uses `planOrder` (for player `goLast` ties) and `tieRand` without `swift_boots` tiebreaking, and does not simulate `useMulligan()`.
