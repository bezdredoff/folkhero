# ExileCon combat production research
Status: secondary-source research; verify against full recordings before treating exact claims as authoritative.

## References
- ExileCon 2026: Two Decades of Path of Exile Boss Design, Mark Roberts: https://www.youtube.com/watch?v=MxyufdrIQn8
- Shared humanoid rigs segment: https://www.youtube.com/watch?v=MxyufdrIQn8&t=1254s
- Live ability authoring segment: https://www.youtube.com/watch?v=MxyufdrIQn8&t=2457s
- Event index: https://poedb.tw/us/exilecon
- Secondary notes: https://exile.codex-wiki.com/news/events
- ExileCon 2023: The Bosses and Monsters of Path of Exile 2: https://www.youtube.com/watch?v=5ji6yuWJnac
- Character Skills in Path of Exile 2 transcript: https://lilys.ai/ko/notes/413704

## Reported observations
Shared skeletons and animation libraries, placeholder animations before final art, animation event binding for damage/VFX/SFX, and parameterized ability templates. Secondary notes describe a live Rust King lightning-ring attack assembled from an existing area template (100 strikes over four seconds), and report thousands of abilities using that template. Exact counts and timings are unverified here. The notes also describe animation reuse between an NPC and a boss. Weapon-specific animation compatibility remains necessary; this does not establish that every boss can use every weapon.

## Application
Use shared actor and ability definitions for heroes, NPCs, enemies and bosses; compose data rather than fork runtime. Provide a real combat sandbox and authoring tools before mass content production. See [Combat Workshop](../Technical/Combat_Workshop_Spec.md). This is a Folkhero proposal, not a claim about GGG's internal implementation.
