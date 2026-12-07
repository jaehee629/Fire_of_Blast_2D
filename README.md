# Fire of Blast

A belt-scroll 2D action game that runs in any browser from a single HTML file. All art (hero and monster sprite sheets, backgrounds) is baked into `index.html`, so it plays offline.

**Play:** open `index.html` in a browser, or visit the GitHub Pages site once enabled.

## Controls
- Arrow keys: move
- F: attack
- Space: dodge (10 s cooldown)
- Q / W / E / R: skills
- 1-4: potions
- S: status window (stats, skill tree, equipment)
- Enter: talk to a rescued villager
- Esc: pause

## Systems
- Three classes: Warrior, Sorcerer, Martial Artist
- XP from monsters, max level 20; each level gives 3 stat points and 1 skill point
- Stats: Strength, Dex, Life, Energy (+5 per point)
- Skill tree: Q at level 1, choose one of two W skills at level 3, one of two E skills (per W branch) at level 6, R at level 10. Learned skills can be leveled up.
- Miss chance: 30% at equal level, +10% per enemy level above you, -5% per Dex point
- Stage 1: five areas ending with the Goblin Chief
- Villagers: one per area. Keep them alive while clearing the wave, then talk to them for a random-box item.

## Release
v0.1.0 — first playable: Stage 1, three classes, RPG progression.
