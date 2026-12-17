# Babel

A minimalist pixel-art tower defense game where the attacks never stop. Angels descend from heaven on an ever-growing Tower of Babel (left half of the screen) while you build up the town (right half) with the resources you grind out of combat.

This is a greybox prototype of the core loop, built with [Phaser 3](https://phaser.io).

## Play

Open `index.html` in a browser. Phaser loads from cdnjs, so you need a connection.

## What's in the prototype

- A constant trickle of weak angels drops brick and bitumen.
- Town buildings: Buttress yard (widens the tower for more weapon slots per floor), kiln, bitumen pit, barracks, masons' guild, scribe house, feather forge, alchemist.
- Raise floors and mount archers or ballistae per slot. Taller towers make the angels stronger.
- Call a wave for feathers and halo shards. Failing one collapses about a third of the tower and damages town buildings.
- Confusion of tongues: past six floors the town loses efficiency until you build scribe houses.

Black screen with white outlines and pixel-font text. Angels, the tower and the town are coloured pixel line drawings, generated in code, with compact dropdown menus (buildings, tower, chronicle) above a bird's-eye map of the town around the tower's base.

All sound is synthesised in the browser with the Web Audio API: sound effects for combat, building and waves, plus a looping synthwave track in the Hijaz mode (four-on-the-floor kick, gated snare, pulsing saw bass, supersaw pads, delayed arpeggios and a saw lead) that intensifies during waves. Sound and music can each be toggled off.

Numbers are placeholders and not yet balanced.
