# Combat Workshop
Status: proposed v0.1, December 2026. Documentation only; implementation not started.

## Purpose
Prove a small team and AI agents can create, inspect and test combat content without changing core code for each enemy or spell. One production runtime for game and sandbox. No parallel simulation authority.

## Data model
ActorDefinition: stable ID, model/rig, animation profile, equipment/socket bindings, stats, faction, controller (player/AI/manual test), ability references, AI profile, resistances, elite modifiers, optional boss phases. Heroes, NPCs, monsters and bosses share this contract; bosses add phase/transition rules and control policy rather than a separate combat engine.
AbilityDefinition: stable ID, targeting (self/entity/ground/direction), delivery (melee/projectile/instant area/persistent area), geometry (circle/sector/line/ring), range/radius/angle, windup/active/recovery/cooldown, damage type and scaling, status effects, force/heavy tags, pattern count/spacing/interval, animation event references, VFX/SFX, weapon/rig restrictions. Small/large attacks are parameters. Runtime validates references and compatibility.
ReactionDefinition: trigger, required states/tags, priority, result, duration, consumption, propagation, exceptions. Prevent recursion loops; deterministic ordering and host authority. Boss hard control maps to safe effects (e.g. stagger buildup) rather than blanket immunity.
EncounterDefinition: actor IDs, positions, teams, spawn rules, seed, weather/surfaces, objective, optional boss phase setup.
Version schemas; validate on save and in CI; stable references, readable diffs, migration strategy. Agents use same data and validators as human editors.

## Tools
| Tool | Minimum function |
|---|---|
| Actor Builder | Select compatible model/rig/weapon, abilities, AI, stats, elite/phase modifiers |
| Ability Builder | Compose four delivery templates; preview geometry and parameters |
| Reaction Editor | Inspect/edit rules and priorities, validate conflicting/recursive reactions |
| Animation & Effects | Bind impact, projectile spawn, hitbox windows, VFX and SFX to animation events; preview/scrub |
| Encounter Builder | Place actors, assign teams, select environment and seed |
| Combat Sandbox | Run actual combat runtime with immediate parameter preview and explicit save |

Use existing engine inspector/resources and simple forms first. Custom timeline/graph UI later only when justified. Preview edits isolated from production until explicitly saved. No requirement for arbitrary weapon/rig combinations.

## Rig strategy
Humanoid shared across heroes, NPCs, undead and compatible bosses; quadruped for wolves/dogs; reptile for lizards; large creature rig only if humanoid adaptation fails. Standard sockets, scale conventions, retargeting and animation event contracts. Validate equipment, locomotion, attack clips and sockets. Placeholder art must support gameplay tuning before final art. Reuse does not excuse unreadable silhouettes.

## Sandbox
Hero vs dummy/enemy/group/boss; enemy vs enemy; AI vs AI; two-player co-op; environmental tests; stress tests. Possess any compatible actor and manually trigger its abilities; switch AI/player control; set factions, spawn counts, health, cooldowns, statuses, weather and surfaces. Pause, slow motion, step, reset, seed, save/load scenario. Show hit/hurtboxes, targeting, AI decisions, status timers, damage and reaction event chain. Log source/target/ability IDs, timestamps, state before/after, seed and configuration revision. Host-authoritative co-op; replay/debug reproducibility within supported simulation guarantees, not assumed cross-platform bitwise determinism.
Example fixture from UI exploration: drowned actor, staff, instant Lightning AoE, radius 4m, damage 50, windup 0.8s, cooldown 1.5s, four targets, wet arena. Illustrative only; compatibility and balance unverified.

## Delivery sequence
P0 shared runtime/data contracts and first playable hit; P1 sandbox spawn/control/debug; P2 ability templates; P3 actor/rig/equipment authoring; P4 reaction rules; P5 encounters/boss phases; P6 extensibility tests; P7 assemble slice. Iterate with playable combat throughout, not a months-long editor-first project.

## Extensibility acceptance
Create large cold burst, triple projectile, persistent lightning field, cold archer, lightning elite drowned without editing core runtime. Test all four delivery types with both hero and enemy controllers, reaction sequencing, boss-safe control, two-player synchronization, invalid references, incompatible rig/weapon, reset and seed reproduction. New elements may need new reaction/effect primitives, art and audio; do not promise cosmetic-only changes. Measure time and code diff. Provisional graybox targets: attack variant 5–10 min, effect combination 15–30 min, actor from ready assets 30–60 min, elite 10–20 min, encounter 15–30 min, boss 2–4h. Excludes art, QA and final balancing; validate empirically.
