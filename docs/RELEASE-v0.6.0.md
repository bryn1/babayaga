# Baba Yaga — v0.6.0 "D2 Feel" (2026-11-08)

The FEEL release: built directly from the owner's two experience reports —
"the movement is very unsmooth / no ground textures / no attack motions / monsters appear out
of nowhere / can't kill enemies by clicking" (2026-11-05) and "diablo 2 has the camera fixed
on the hero ... a lot more zoomed in than diablo 2" (2026-11-05).

## What shipped (each verified by an automated leg that was red-proven, plus orchestrator own-eyes)
- GROUND PAINTS: painted isometric floor + per-area themes (cobblestone town, moss/water marsh), with a shipping gate that FAILS a grey world.
- ALIGNED WORLD: exact serpentine-lattice inverse — hero stands ON his tile (proved for all cells vs engine MapToLocal).
- LEFT-CLICK KILLS: LMB attacks (click-to-move preserved), torso-sized hit-boxes that match the sprite, kills STAY dead through re-entry; controls line painted in-game.
- D2 CAMERA: locked dead-center on the hero, world scrolls, edge-clamped at map borders; zoom widened (25 cells across, derived from LoD proportions), and the camera GLIDES with the hero.
- SMOOTH MOVEMENT: hero glides tile-to-tile (presentation lerp; the sim stays discrete — story corpus byte-identical across all of it).
- ANIMATIONS: walk/idle pose-swap from shipped sheets, MONSTER idle cycles + death fade, ATTACK POSES (new art, hero-attack E/N/S/W) + white hero flash / red monster hit-flash.
- MOB SCALE: monsters halved — hero:mob height ratio 1.38 (D2 anchor 1.42, measured), feet on their tiles, click-what-you-see re-proven.
- BOTTOM-BAND HUD: life/mana orbs (corner-hugging, screen-edge-clipped like LoD), belt row 1-4, XP bar + level chip, original Slavic wood/gold styling (zero D2 assets).
- BIGGER WORLD: fields 26x26 / town 20x20 (per-kind extents). The story byte-anchor moved LEGITIMATELY (world geometry changed) and was RE-PINNED with the old value kept as SUPERSEDED — pair-identical captures on both sides.
- WALK CADENCE: ~2 cells/s (8.5 s town-cross, D2 range 8-12 cited); attacks stay synchronous (17 ms click-to-swing measured).

## Known limits (honest)
- Town has NO buildings art yet; fields wider than before but NOT yet D2-vast; no monster respawn cadence (dead areas stay empty that session); left text column duplicates some band truths (awaiting owner de-dup ruling); belt cells fill only via data paths today (no click-to-fill); orbs are 2.5x-upscaled art (native 160px orb art ordered); one fence-tile reads grey on some rows; save system v7 (v8 upgrade rider pending).
- Windows runtime beyond the title screen remains UNVERIFIED on real Windows (Linux Xvfb carries the runtime verification; vm120 keyboard injection unproven).

## Verification gates at this tag
Story stdout md5 7258e62d4f3242f0a45d5409b2528dc7 x2 (pair-identical; prior 40c1e0a2 SUPERSEDED, pre-26/20 geometry); 641 xunit tests; six windowed legs (CAM/GROUND/SMOOTH/ANIM/MOBSCALE/HUD_BAND) green together; board trail on Mission Control (MC 11735 workspace).

## Asset
babayaga-windows-x86_64-v0.6.0-feel.zip — full playable folder (BabaYaga.exe + .pck + data/ + self-contained runtime), Windows x86_64, no installs. Built from the tagged commit; layout identical to v0.5.0.
