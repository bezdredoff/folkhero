# Decision Log

This file records high-impact product decisions so they do not exist only in chat.

## 2026-10-17 — Design lock pass

### Genre / progression
**Decision:** Folkhero is a story-driven systemic co-op action RPG / hack-and-slash with persistent progression.

**Rejected direction:** primary roguelite/run-reset structure.

### Initial classes
**Decision:** Start with only two foundational archetypes:
- Warrior;
- Vedun.

Future classes are out of current scope.

### Warrior weapons
**Decision:** Initial weapon families are axe and spear.

Rogatina and scythe/battle-scythe are saved for later variation.

### Skill controls
**Decision:** Basic attack + up to 4 active skills.

Initial class resource model is cooldown-only.

No mana/stamina/rage at first.

### Universal dodge
**Decision:** No universal dodge/roll requirement.

Mobility/defense can come from class/weapon/skills.

### Physical damage
**Decision:** Physical is one undivided damage type.

Do not split into slash/pierce/blunt.

### Core status/system set
**Decision:**
- Wet;
- Fire/Burning;
- Cold/Frozen;
- Shock/Lightning;
- Poison;
- Curse.

Bleed is deferred.

### Initial reactions
**Decision:**
- Wet + Cold -> Frozen;
- Wet + Lightning -> stronger Shock/Chain;
- Wet + Fire -> suppress/extinguish;
- Wet + Poison -> contaminated water/spread;
- Frozen + Heavy -> Shatter;
- Curse can modify/combine with any core direction.

### Environment
**Decision:** Limited but important systemic surfaces:
- water/wet ground;
- snow/ice;
- fire;
- poisoned water.

Weather materially changes combat.

### Weather
**Decision:** Rain, heat, cold, blizzard/deep snow and fog are gameplay modifiers, not only visuals.

### Ornament model
**Decision:** Hybrid learned-recipe model.

Find/learn an ornament once -> it becomes permanent knowledge -> community craftsman can apply it for resources.

### Ornament slots
**Decision:** Baseline one primary ornament per equipment item.

Possible rare/unique double-ornament exception later.

### Affinity totals
**Decision:** Ornament affinities are summed across the entire equipped build.

Thresholds can change skill behavior/type.

### Build specialization
**Decision:** Baseline build supports one primary + one secondary affinity.

Future magic classes may intentionally break this rule.

### Item longevity
**Decision:** Weapons are long-lived platforms and can remain useful for a large part of the game.

Avoid constant stat-stick replacement.

### Rarity
**Decision:** Use fewer rarity tiers because loot is less frequent/more meaningful.

Superseded by the four-tier decision of 2026-12-13 below.

### Crafting
**Decision:** Eventual actions:
1. apply/change ornament;
2. upgrade base stats;
3. rare special modification.

Implementation priority is ornament first, upgrades later, special modification much later.

### Inventory
**Decision:** Minimal inventory friction; separate ornament library; shared hub stash.

### Economy
**Decision:** 1 normal currency, 1–2 common materials, few rare regional/folklore materials.

### Loot/farming
**Decision:** Best rewards often come from bosses/quests/dungeons/exploration/events, but repeatable farming in dungeons and wilderness is intentionally supported.

### Procedural generation
**Decision:** Use a Path-of-Exile-like philosophy:
authored modules + rule-based assembly + authored anchors + procedural route/encounter/event/weather variation.

### Enemy categories
**Decision:** Four major content categories:
1. humans;
2. neutral/territorial spirits;
3. inherently dangerous supernatural creatures;
4. cursed/corrupted beings.

### Boss count
**Decision:** First full game target ~10–12 bosses.

At least one meaningful main-quest boss per act plus selected side/dungeon bosses.

### Boss status rules
**Decision:** Bosses participate in the same status/reaction system.

Strong crowd-control maps to boss-safe reduced effects rather than broad immunity.

### Defense
**Decision:** Armor for Physical plus individual Fire/Cold/Lightning/Poison/Curse resistances.

### Healing
**Decision:** Limited healing charges, safe-point recovery, later build-based healing.

### Death
**Decision:** Moderate checkpoint penalty; keep level/equipment; lose some temporary outing resources; partial enemy reset.

### Co-op Downed
**Decision:** Downed/revive before full respawn.

### Camera
**Decision:** Fixed/limited-rotation 3D top-down/isometric camera with controlled zoom.

### Art direction
**Decision:** Deliberately stylized, chosen partly for AI-assisted/modular/procedural production and mobile scalability.

### World structure
**Decision:** First full game target:
- 3 major reusable regions;
- 5 acts;
- ~8–10 hours mandatory story;
- ~12–15 hours typical first playthrough.

### Main quest structure
**Decision:** Fixed story + variable journey.

### Consequences
**Decision:** Medium-strength systemic consequences with local, regional and a small number (~3–5) of campaign-level decisions.

### Narrative setting
**Decision:** Alternate-history late GDL / early PLC, using the Livonian War as historical skeleton.

Real historical names/events may be used.

### Inciting incident
**Decision:** A ritual at a spring/marsh maintains a pact with a local Bolotnik. New authority destroys/suppresses the site; heroes resist; pact breaks; heroes become fugitives.

### Military program
**Decision:** Higher leadership knows the supernatural is real and sanctions deliberate military exploitation; a dedicated military organization runs operations.

### Home/displacement
**Decision:** Home is not destroyed; it becomes politically inaccessible.

The displaced village community is a recurring hub/social anchor.

### Return-home ending
**Decision:** Only two major routes:
1. protection/patronage from an influential side;
2. gray political change that makes return possible.

### Companions
**Decision:** No permanent controllable companion-party system.

Temporary support NPCs are allowed.

### Hubs
**Decision:** The same core displaced community reappears in changing regional hubs.

### Platform
**Decision:** PC-first development/Early Access; mobile-aware architecture; iOS/Android later.

### Co-op commitment
**Decision:** Co-op is required in the first Early Access release and must be validated early.

Long-term target 1–4; initial focus solo + 2-player.

### Co-op campaign ownership
**Decision:** Character progression belongs to each player; quest/world-state progression belongs to the host.

### Early Access scope
**Decision:** One region is enough for first EA if it proves seasonal/weather/systemic reuse.

First EA includes a complete Act I with ~2–3 hours main story plus side/farm/replay content.

### Monetization
**Decision:** Premium buy-to-play.

No sale of power, ornaments, loot, energy or progression acceleration.

### Vertical Slice
**Decision:** 20–30 minute slice with:
- Warrior + Vedun;
- solo + 2-player co-op;
- basic attack + 2 skills/class;
- core statuses/reactions;
- ornament thresholds;
- meaningful weather;
- procedural forest/swamp;
- authored quest anchor;
- normal enemies + elite + boss;
- Downed/revive;
- community NPC mini-hub;
- reward/build swap;
- meaningful replay.

## Open prototype/research decisions

These are intentionally not locked yet:
- final class names;
- rarity contrast testing and drop rates;
- exact networking technology;
- exact target-selection algorithm;
- exact status/affinity numeric thresholds;
- exact equipment slot count;
- exact first enemy roster;
- exact military service name;
- final visual reference board;
- detailed Act I quest scripts.


## 2026-10-18 — Systemic 3D art-direction lock

### Rendering / production language
**Decision:** Folkhero uses simple modular 3D with large readable forms, flat/soft-shaded materials, restricted palette and low texture noise.

**Rejected as production target:** painterly/illustrative rendering that requires dense unique detail or makes gameplay assets read as 2D art.

### Asset multiplication
**Decision:** Prefer a small number of reusable base meshes multiplied through:
- modular attachments;
- palette/material parameters;
- weather/season states;
- damage;
- gameplay status;
- corruption.

### Historical silhouette
**Decision:** Simplification must preserve historically plausible late-16th-century regional silhouettes and construction logic, especially architecture and clothing.

### Mobile readability
**Decision:** Art is authored for top-down mobile readability first. Large shape/color masses outrank micro-detail.

### Corruption
**Decision:** The “Cursed Treasures” dark/corrupted visual language is a reusable overlay/state, not a separate base rendering style.

### VFX
**Decision:** Persistent state VFX stay restrained. Bright effects are primarily reserved for short gameplay reactions, attacks and telegraphs.

## 2026-10-18 — Concept preparation standards
User sequence: resolve documentation/research gaps, then discuss designs, then try generation. No generation in this pass.
- Individual modeled objects require separate high-resolution multi-view packets and explicit metric scale relative to a fixed human ruler; delivery details in Docs/Art/Asset_Sheet_Standard.md.
- Mobile readability does not replace PC-first implementation. PC HUD is primary; touch is a separate comparison, with HP/cooldowns and no new resource bars.
- Earlier painterly moodboard wording is superseded by simple modular 3D.
- Keep source evidence, later ethnographic continuity, visual target approval and deliberate fiction separate.
- Record all 60 backlog tasks; do not mark missing images as generated/approved. Final asset counts follow selected child-object briefs.
- House construction, local date/authority, clothing cuts, motifs, roster and target images remain open where evidence or selection is missing. Documentation standards do not approve a design.

## 2026-10-18 — Home village, households and hero concept briefs
User-approved discussion consolidated in:
- [Act I Village Design](../Art/Act_I_Village_Design.md)
- [Act I Community](../Vision/Act_I_Community.md)
- [Act I Character Briefs](../Art/Act_I_Character_Briefs.md)

Decisions:
- Modest rural village; low log houses, simple pitched thatch roofs, small membrane windows with shutters as selected game treatment, low stone supports. Baseline smoke-heated house; exact exhaust open.
- Hazel wattle and pine pole/plank fences accepted as sufficient material extrapolation; stronger horse enclosures, researched joints/braces.
- Shared sweep wells for clusters of 2–3 simple homes, household wells for larger livestock farms with neighbor access; windlass on higher/deeper sites. Natural-drop stream watermill, no large millpond.
- Family economy: children/teens graze stock, no dedicated shepherd; miller is also carpenter/joiner; no dedicated potter.
- Local Belarusian/Ruthenian residents are a substantial majority; provisional 80–90% target and 12–16 additional local households need census reconciliation. Minority households are individual authored families; Cossack past is biography.
- Weaver household: mother, husband, three daughters, mother's elder sister, grandmother. Only eldest daughter leaves; she supplies ornament service. Others stay.
- Initial displaced group includes daughter, smith, Roma healer. Smith/healer relatives and hunter's later participation remain open. Miller/starosta/most residents stay.
- First civilian pair shares identity across warm, cool/rain and winter clothing. Wool cloth and sheepskin are baseline; wild fur limited to researched individual details.
- First male Warrior and Vedun references, normal proportions and minimal metal. Warrior axe/spear and necessary fittings; no baseline metal armor. Vedun wooden staff and small useful kit. Does not lock future player gender/customization.
- No images generated/selected and no historical certainty invented. Read evidence dossier R11–R18 for additional scoped sources and fiction boundaries.

Open: exact names/ages where ranges, full population, date/authority, local costume details, motif set, mechanism/equipment geometry, departure causes/relatives and selected image targets.

## 2026-10-18 — Environment and visual production discussion
See [Environment and States](../Art/Act_I_Environment_and_States.md) and [Production Pilot](../Art/Concept_Production_Pilot.md).
- Upper Berezina modern habitat evidence informs forest/wetland assembly, not exact historical percentages.
- First route reduced to forest path/wet alder woodland/stream. One bridge and one ford; other crossing families deferred.
- Ritual landmark is a natural boulder at spring. Authority heavily fragments it and permanently removes part; exact method/motive open.
- Bolotnik: standard humanoid-compatible body, heavy torso, full human limbs/hands/bare feet, plain mossy shirt/trousers/belt, broad nose/heavy cheeks/simple mouth/concealed eyes, short clumped hair/small beard. Suggested height still provisional. No combat mechanics locked.
- Well-supplied visiting troops use mainly wool cloth and leather; military family reused later. Gray-blue/linen/dark-brown/muted-red palette accepted as art, not historic uniform.
- Violet/plum is persistent Curse cue with rare lilac activity; seasonal colors remain. Other state cues in Environment and States.
- Water uses shared parameterized family; natural peat-dark water is not automatic poison.
- Pilot: one house/tree/ground-water/civilian/Bolotnik. Approve base before consistent modeling sheets/state multiplication; no combinatorial concept batch.
- User requested documentation then creation. First creation is one provisional house exploration under the image-generation workflow; no mass asset production authorized.

## 2026-10-18 — Selected pilot images and state composition
[Review](../Art/Concept_Pilot_Review.md) · [Actual native images and manifest](../../References/Targets/Act_I_Pilot/README.md).
- Five bases selected individually: House A, simplified black alder, simplified ground/water patch, simplified male civilian, greener mossier humanoid Bolotnik.
- House A now uses continuous low irregular fieldstones with large partly buried boulders, round logs, moss chinking, tar-dark corners and minimal boards. This supersedes isolated supports for this asset only; exact construction is accepted extrapolation.
- Winter civilian/house/alder/terrain selected as exploration directions. Winter alder twigs require simplification; costume construction remains provisional.
- Terrain Curse and winter + Curse selected: localized plum/inky-violet stains and sparse lilac activity preserve seasonal colors; same base/mask composition proposed.
- Store 17 unresized PNGs (11 selected, six superseded/rejected), dimensions/hashes/edit lineage and scoped approvals. No invented final resolution, measured height, historical certification, shader validation or production throughput.
- These studies remain incomplete modeling packets. Bolotnik scale/ruler repair, coherent dimensions/views, rain/wet and gameplay-camera/URP tests are still required. Existing 60-task plan and human review gates remain.

## 2026-10-18 — Village layout and concept continuation

User approved exactly 23 households (HH-01–09 plus HH-10–23), functional yard assignments, dry ridge/lower terrace, field/pasture/utility access, no village church and burial ground on a hill by the lake beyond the forest. Initial four-house art was insufficient; rectilinear schematic was rejected for estate-road crossings and terrain mismatch. Revised terrain schematic accepted; full generated image remains provisional, not proof of 23 mapped estates. Preserve all 20 new PNGs, earlier variants and bridge with unreviewed status. Outdoor hearth explicitly accepted; other utility sheets retain their scale/view caveats. See [plan](../Art/Act_I_Village_Plan.md) and [review](../Art/Village_Concept_Review.md).

## 2026-12-13 — Expedition decisions

The [expedition rules](../GameDesign/Expeditions.md) supersede generic safe-point flask refills. Keep cooldowns without mana. One health flask refills at home and springs. The needle’s eye supports a round trip to the current hub with a simple opening effect. Separate material storage is provisional. Group victory bonuses are optional. Supernatural mound depth must be finite and balanced. Numerical tuning remains open.

## 2026-12-13 — Rarity, marsh lizards and regional tales

Adopt [four equipment tiers](../GameDesign/Progression_and_Itemization.md#rarity) with independent uniqueness. This replaces the provisional three-tier estimate. Keep drops selective.

Adopt the [seasonal lizard family and Copper Mountain](../GameDesign/Copper_Mountain.md) as design direction. Preserve a peaceful route with Медная Пані, a Яшчур-inspired quest and understated local humor. Dragons remain hearsay. Encounter counts, quest branches and dialogue are proposals. No expansion of PP-01 or the vertical slice.
