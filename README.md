# Fire of Blast 2D — Lanebreaker

A belt-scroll 2D action game that runs in any browser from a single HTML file. All art (hero and monster sprite sheets, backgrounds) is baked into `index.html`, so it plays offline.

**Play:** open `index.html` in a browser, or visit the GitHub Pages site once enabled.

## Controls
- Arrow keys: move (up/down change lane)
- F: attack (melee, press repeatedly to combo)
- Space: jump
- G: dodge (brief invincibility)
- Q / W / E / R: class skills (R is the ultimate, opens at level 10)
- 1-4: potions (Health, Mana, Elixir, Stone skin)
- S: status window (stats and skill tree)
- Enter: confirm, Esc: pause

## Systems
- Three classes: Warrior, Sorcerer, Martial Artist
- XP from monsters, max level 20; each level gives 3 stat points and 1 skill point
- Stats: Strength, Dex, Life, Energy (+5 per point)
- Skill tree: Q at level 1, choose one of two W skills at level 3, one of two E skills (per W branch) at level 6, R at level 10. Learned skills can be leveled up.
- Miss chance: 30% at equal level, +10% per enemy level above you, -5% per Dex point
- Stage 1: five areas ending with the Goblin Chief

## Release
v0.1.0 — first playable: Stage 1, three classes, RPG progression.
