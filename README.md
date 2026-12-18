# Babel

A minimalist pixel-art tower defense game where the attacks never stop. Angels descend from heaven on an ever-growing Tower of Babel (left) while you build up the Lower City (right) with what you earn in combat.

Built with [Phaser 3](https://phaser.io). Open `index.html` in a browser (Phaser loads from cdnjs, so you need a connection).

## Gameplay

- **Endless watch:** Watchers attack continuously. Between Judgments the stragglers only carry a small tithe of gold (10 + 2 per Judgment), which refills by about 1 gold every 8 seconds, so waiting around earns little. Automatic defenders fire on their own; you can also click angels to strike them.
- **Judgment waves:** call them when ready. Survive for gold and Aether, unlock the next tier and allow the tower to ascend. Every fifth Judgment brings an Archangel boss with lightning strikes, an enraged second phase, a boss bar and a lightning countdown.
- **Economy:** gold comes mainly from Judgments (30 + 10 per Judgment) and from angels killed during them. Aether is 1 per Judgment, 2 on Archangel Judgments. Angel health grows faster than linearly with each Judgment, so the tower has to keep pace.
- **Defeat:** every floor destroyed or the Archangel lands. A quarter of the deployed defenders are lost, one building is disabled until the town is repaired, and the Judgment doesn't advance. Upgrades, specialisations and workers are kept, and if every floor fell the foundations hold: the first floor is restored at half health. A Judgment can't be called with no floor standing.

## Enemies

Watcher (basic), Guard (tough wave attacker), Herald (dashes halfway down), Throne (shield absorbs the first hit), Virtue (heals allies), Archangel (boss). Each type favours different floors, and their attack paths are shown.

## Town

Barracks (archers, netters, recruitment capacity), Foundry (ballistae, piercing cannons), Masons' hall (workers, floor durability, storm spires), Temple (inquisitors, Smite). The town view opens as a close-up of a hidden shrine tended by a handful of robed faithful. As you play, build and survive Judgments, the view pulls back: footpaths become paved, lamp-lit streets, houses spread outward, crowds walk the roads and finally a wall rises round the Lower City. Building the Temple turns the shrine into a crenellated temple. A Whole street button shows every plot at any time.

The right panel is street first: tap a building in the street (or its tile on the Town card) to open a large card with its build/upgrade button and what it trains. Tap a floor on the tower, or in the Town card's floor list, to open the floor card: health, Mend and Upgrade buttons, and a tile per defender slot. Tap an empty slot to pick a defender from a list of icon tiles; tap a filled slot to move it to another floor, set its target and choose a specialisation. Defenders can also be dragged: pick one up from a tower window on the battlefield and drop it in any window on any floor, or drag a slot tile in the floor card onto another slot or onto a floor tab. Defenders land in exactly the window you drop them on, and recruits fill the empty slot you tapped. Dropping on an occupied slot swaps the two. Ascend sits with Smite and Call Judgment under the battlefield.

## Tower

Starts at three floors; each ascension costs gold and Aether. Every floor has its own health, upgrade level (3 to 6 slots, up to +75% damage), specialisation (Rangers, Siege, Sanctum) and targeting (nearest, strongest, fastest). Defenders can be moved or swapped between floors. Floors can be mended or rebuilt, and mason workers climb the scaffolding to repair and reconstruct them automatically.

## Look and sound

Blacks, browns, sepias and umbers on a tan background: pixel fonts and pixel line art under an eclipse and engraved clouds, over hatched mountains, cypresses, hilltop temples and an aqueduct. All sound is synthesised in the browser: sound effects for combat, building and waves, plus four music tracks that intensify during Judgments. Vigil, a sparse, drumless piece of drones, bells and a distant voice, plays alone through the first three Judgments while the city is founded. After that the music rotates every few loops between Ziggurat (synthwave in the Hijaz mode), Bitumen (slow and heavy, in the double harmonic scale) and Confusion of Tongues (fast Phrygian arpeggios with a choir). Hover the Music button to see what's playing.

Progress saves automatically in the browser, and saves from the earlier prototype are converted.
