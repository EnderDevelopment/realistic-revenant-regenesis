# Realistic Skeleton (Minecraft Bedrock Add-on)

Realistic Skeleton is a Minecraft Bedrock add-on that adds a custom hostile mob, `enderdev:realistic_skeleton`, built around a detailed bone-by-bone anatomy model: an anatomical skull with cranium, separate movable jaw and hollow orbital eye sockets, a neck spine, a multi-row ribcage, a pelvis, and two-segment jointed arms and legs ending in feet. It ships as a behavior pack with hostile AI, natural spawn rules and loot, plus a resource pack with the custom geometry and spawn egg, ready to pack as an `.mcaddon`.

## Contents
- **Behavior pack** (`realistic_skeleton_BP`): entity definition with melee AI (targets players and iron golems, strolls, looks at players and around), 20 HP, knockback resistance, XP reward, spawn rules (overworld surface, dark/night, herds of 1–3), loot table (bones and arrows) and gear table.
- **Resource pack** (`realistic_skeleton_RP`): custom geometry model `geometry.enderdev.realistic_skeleton` (64x64 UV layout), client entity definition with a bone-colored spawn egg, look-at-target and vanilla skeleton animations, and a render controller.

## Note on the texture
No PNG texture file is included; the client entity references a texture you must create at:

```
realistic_skeleton_RP/textures/entity/realistic_skeleton.png
```

Make it 64x64 pixels, matching the UV layout in `realistic_skeleton_RP/models/entity/realistic_skeleton.geo.json`. Suggested palette: aged off-white bone (#d9d4c7) with darker recesses (#4a4a48) for eye sockets, joint gaps and cracks. Key UV areas: head [0,0] (5x5x5), jaw [40,0], ribs [0,16]–[0,24], arms [40,16]–[40,24], legs [0,32].

## Install
1. Pack the behavior and resource packs into an `.mcaddon` archive.
2. Open the `.mcaddon` on any Minecraft Bedrock Edition device — both packs install automatically.
3. Enable both packs in your world settings.
4. The skeleton spawns naturally on the surface of overworld biomes in low light, or summon it manually:

   `/summon enderdev:realistic_skeleton`

## Use
1. Enter an enabled world and explore dark surface areas at night to find skeletons (groups of 1–3).
2. Use the spawn egg from the creative inventory for instant testing.
3. Skeletons are hostile: 20 HP, 2 attack damage, 1.2x melee speed, and they target players and iron golems within 24 blocks.
4. On death they drop 1–3 bones and 0–2 arrows, plus 5 XP if killed by a player.

## Compatibility
Animations are wired to vanilla skeleton animations (`animation.skeleton.move`, `animation.skeleton.attack`); exact in-game look depends on your texture and should be verified in-game.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/78a9dcfa-d8cc-4738-849b-e80acf2002cb?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=78a9dcfa-d8cc-4738-849b-e80acf2002cb
