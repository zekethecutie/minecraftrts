# RealmShift RTS

A Bedrock-native RTS foundation for Minecraft Bedrock Edition.

## Scope

RealmShift RTS provides a script-driven RTS layer using supported Bedrock APIs:

- Automatic player initialization and RTS hotbar controls
- Handbook onboarding and training-match teleport guidance
- Territory outposts, capture progress, economy, and supply efficiency
- Vanilla-block procedural structure construction
- King aura, recruitable units, builders, and basic command orders
- Possession mode, transport loading approximation, and siege orders
- Deterministic opponent AI with difficulty levels, production waves, and Farm/Windmill planning
- Compact action-bar minimap showing nearby territory ownership
- Reload-safe structure metadata, unit reconstruction, stale-site cleanup, and explicit match results
- Elo-style rank progression through scoreboard objectives
- In-world visual feedback: rotating Windmill blades, moving Farm markers, reversible Barracks gate motion, capture/combat rings, ambient structure particles, and progressive construction scaffolds

## Engine-compatible design

Bedrock does not expose every desktop/Roblox input primitive. This pack therefore uses reliable equivalents:

- Target baseline: Bedrock 1.21+ with the Script API experiment enabled.
- Runtime modules: `@minecraft/server` and `@minecraft/server-ui` only.
- State is stored in scoreboards and a world dynamic-property JSON snapshot.
- Unit entities are rediscovered from `rs_unit`, `rs_owner_*`, and role tags after reload.
- The pack should be tested in a copy of a world first; procedural structures modify blocks around the player.

The following mechanics are intentionally approximated where Bedrock does not provide a supported server API:

- Item use and sneak interactions replace raw key detection.
- Form-based selection and nearby-unit commands replace arbitrary drag-box selection.
- Action-bar minimap symbols replace a texture-rendered world map.
- Procedural block placement replaces runtime loading of arbitrary `.mcstructure` files.
- Camera possession uses supported camera commands where available and falls back to normal third-person view.
- Raw Q-key, arbitrary drag-box input, and client-side mouse hooks are not available to the server script.
- The minimap uses action-bar symbols; a texture-backed map can be added later through the resource-pack extension points.
- Runtime `.mcstructure` loading is not required; structures are generated from vanilla blocks.

## Installation

Import both packs from `packs/behavior` and `packs/resources` into a world with the required Script API experiments enabled. The behavior pack's script entry point is `scripts/main.js`; its manifest also declares the matching resource-pack dependency.

## Controls

- Slot 1: claim nearby outpost / territory
- Slot 2: choose and place a structure blueprint
- Slot 3: command nearby allied units, set rally points, and open Army Orders
- Slot 4: possess or release a nearby allied unit
- Slot 5: open Command Center
- Slot 6: open tools and difficulty controls
- Command Center: use Tactical Map for an outpost/supply overview and Army Orders for unit composition, rally points, movement, attack, transport, and return orders
- Handbook: open the interactive tutorial
- Sneak + use: context action for the held RTS item

## Development

The script is intentionally dependency-free and uses only `@minecraft/server` and `@minecraft/server-ui`.

Validation available in this repository:

```bash
node --check packs/behavior/scripts/main.js
python3 -m json.tool packs/behavior/manifest.json
python3 -m json.tool packs/resources/manifest.json
```

A real Bedrock-world smoke test is still required for the exact Script API version enabled by the target client, especially dynamic-property registration, entity riding, health mutation, particle identifiers, and whether a given vanilla entity accepts the selected damage behavior.

## Runtime behavior notes

- The player inventory is wiped once when the player is first initialized and the seven RTS controls (six hotbar tools plus the handbook) are restored periodically if replaced. This is not a server-side inventory lock because Bedrock does not expose a universal inventory transaction-cancel API in every supported release.
- The action-bar HUD is intentionally throttled. The build footprint is only rendered while the Blueprint is selected, preventing preview text from overwriting objectives, Gold, rank, and supply status during combat.
- A player can accelerate capture with the Flag while standing in an outpost radius; units also capture automatically. A player counts as a friendly presence for the accelerated action, while mixed factions leave the outpost contested.
- Match victory is awarded once for destroying the enemy Keep or King. Destroying a player Keep records a defeat and stops AI production for that match.
- AI production is deterministic: the opponent accumulates baseline income plus a fraction of its paired Farm/Windmill and captured-outpost income, sends combat units toward strategic outposts first, and returns Builders to its Keep after construction.
- AI structures are vanilla procedural builds. Expert mode evaluates on a 20-tick cadence and attempts to establish a Farm and adjacent Windmill before launching larger waves when a Builder is available.
- Visual animations are proximity-gated for mobile performance. Windmill blades, Farm markers, and Barracks gate motion use temporary vanilla blocks that preserve and restore the original block type; scaffolds and staged construction blocks are also cleaned up on completion, abandonment, or unload.
- The Command Center is a navigable dashboard with separate Production, Economy, Army Orders, Tactical Map, Codex, Armory, and AI Difficulty stations. The first-join flow opens the Codex and provides a dedicated Training Cell briefing; the Training Cell includes a real tutorial Outpost without affecting live territory totals.
- Recruited units can inherit a player rally point, and moving/attack targets are marked with proximity-gated particle rings so orders remain readable in the world.
