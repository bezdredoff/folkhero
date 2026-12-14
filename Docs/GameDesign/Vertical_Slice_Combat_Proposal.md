# Vertical Slice combat scope refinement
Status: proposal for owner review; does not supersede [committed v0.1](Vertical_Slice_Spec.md) until approved.

## Scope
20–30 min, Warrior and Vedun, solo and two-player host co-op, forest/swamp, procedural modules, authored quest anchor, home/service loop, ornament threshold and replay. No mana/stamina/rage; no universal dodge requirement. Renewable health flask at home/key points. Preserve existing progression ownership and downed/revive.

## Minimal representative combat
Physical plus two magical damage types Cold and Lightning; Wet environmental state. Three reactions: Wet+Cold -> Frozen; Wet+Lightning -> conduction; Frozen+Heavy -> Shatter. Verify state transformation, propagation and consumption, sequential/co-op combinations. Defer Fire/Burning, Poison and Curse runtime content, not future extensibility. Two surfaces (water and candidate ice/dry ground as appropriate; exact second systemic surface TBD), dry/rain weather proposed. Existing v0.1 requires broader damage foundation; this reduction needs explicit approval.

| Class | Basic | Active 1 | Active 2 |
|---|---|---|---|
| Warrior | Physical melee | Wide melee sweep | Heavy instant area ground strike |
| Vedun | Ranged projectile | Lightning instant area | Persistent cold ritual |
Six attacks total, four delivery templates. Geometry, size, range, count, timing and damage are data. Manual aim and smart targeting remain required. Ornaments modify behavior/affinity without a new delivery implementation.

## Enemy diversity
Proposed five visually distinct normal types, one elite and one boss; five tactical roles. Candidate roster, not approved art/lore:
| Actor | Role | Shared template |
|---|---|---|
| Wolf | Fast pack melee | Melee |
| Drowned | Slow wet melee | Melee |
| Cursed archer | Ranged | Projectile |
| Forest spirit | Area control | Persistent area |
| Swamp lizard | Ambush | Wide melee (no poison in slice) |
| Cursed warrior | Elite heavy | Instant area |
| Vodyanoy | Boss, water and phases | Projectile/instant/persistent area |
Boss participates in reactions with safe control mapping. Distinct silhouette, motion, audio and tactical response; recolors do not count as distinct visual types. Reuse humanoid/quad/reptile rigs where feasible; boss rig TBD.
Provisional mature pacing: first two hours ~12 normal/elite types and four boss/miniboss encounters. MVP/Act I 12–16 normal types, 4–6 elites, 4–5 bosses; EA 25–35 normal types, 10–15 elites, 10–12 bosses. Not production commitments; estimate cost after tooling proof. Encounter variety also comes from mixed groups, weather and terrain.

## Acceptance additions
Players can distinguish threats by appearance and tactics; replay differs in at least two existing dimensions. All six attacks use shared runtime; all three reactions visible and reproducible; boss and co-op tests pass. Demonstrate new ability/enemy variants without core code edits per [Combat Workshop](../Technical/Combat_Workshop_Spec.md). Track authoring time, unique rig count, new code vs data, QA effort. Preserve v0.1 until scope approval.
