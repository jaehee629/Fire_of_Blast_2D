# Tale of the Flame Mountain

*Formerly "Fire of Blast". The repository name is unchanged.*

A side-scrolling 2D action platformer in a single HTML file: open `index.html` in a browser, or play it on GitHub Pages if Pages is enabled.

## Controls
- ← / →: move (double-tap to dash)
- ↑ / ↓: climb ladders (hold ↑ to attack or cast upward)
- ↓ on the ground: crouch (↓ + Space drops down through a wooden plank)
- F: attack (press 3 times for the combo)
- Space: jump (press F in the air for the jump attack)
- G: dodge / slide (10 s cooldown)
- Q / W / E / R: skills
- 1-4: potions
- T: status window
- Enter: confirm / talk
- Esc: pause
- K: key settings (every key can be rebound; settings are saved in the browser)
- Backspace: skip the tutorial
- Tab: switch Status / Skills tab
- The mouse works only in menus and the status window

## What's new in v0.13.3 — No more drowning, bigger Icewall
- Monsters no longer fall into the water. The moment one steps or is knocked over a gap it is set down on the nearest bank (knocked down for a moment), so nothing vanishes into the river.
- A monster killed while over the water now dies on the bank and still gives its XP and loot.
- Icewall is now a human-height wall of ice crystals with drifting frost, instead of a low strip of spikes. Its hit box grew to match.
- The HUD's "points to spend" hint names the status key (T) instead of S.

## v0.13.2 — T for status, burning and frozen looks
- The status window now opens with T (S is free). A saved S binding is moved to T automatically.
- Burning: fire attacks (Fireball, Firewall, Meteor, the Fire Spirit) now set foes alight. Flames lick up the body, embers rise, and the fire deals small damage over time. Ice puts the fire out.
- Frozen: a frozen foe is cased in a jagged ice crystal with frost spikes at its feet and a blue tint, instead of a translucent box.

## v0.13.1 — Mage polish, boss arena, animal forms
- Sorcerer jumps higher and farther.
- Sorcerer and Summoner damage now scales with Energy instead of Strength (+5% per point).
- Flashier spells: cast flash, flame-tailed Fireball, crystal Ice Ball, bigger bursts.
- The boss arena is open ground with no upper platforms, so you can attack the chief right away.
- Skill-shaped range markers replace the plain circles: a cracked impact zone for the chief's leap slam, flame lanes for his stomp, a scorched crater for Meteor, a frost crystal for Icestorm.
- Summoner's Wolf, Bear, Panther and Primal Beast forms now draw a real animal instead of a tinted hero.
- Monsters never drown any more; one that falls in the water climbs out on the nearest bank.

## v0.13.0 — Boss phase 2 and skills
- The Goblin Chief now hurls spinning hand axes from range, on top of his swing and charge.
- Beat him once and he rises again: his life refills (and grows), he becomes bigger, fiery and faster, and gains two area attacks: a leap slam onto your spot (watch the target ring) and a flame stomp that sends fire along the ground both ways (jump over it). He also throws two axes at a time and calls a second warband at half life.
- The boss life bar is green, turns orange at half, and flashes red when he is nearly done.
- Falling in the water puts you back further from the edge, so you are not knocked straight back in.
- Jumps are a little higher and longer.
- A fallen villager now lies down as himself instead of turning into a different figure.
- The next wave of monsters arrives much sooner after you clear one, and monsters within a wave spawn faster.

## v0.12.2 — Boss music
- "Dusk at the Village Edge" now plays on the Goblin chief's camp, starting from the beginning each time you enter, with a short crossfade from the field music.
- "Sunrise Determination" keeps playing on every other stage.
- M still turns all music on or off (remembered between visits).

## v0.12.1 — Background music
- "Sunrise Determination" plays as looping background music, embedded in the single file like the art (the file grew to about 18 MB).
- Browsers block autoplay, so the music starts on your first key press or click.
- Press M to turn the music off or on. The choice is remembered between sessions.

## v0.12.0 — Stage polish
- Villager: the treasure villager is never placed on a boulder any more. She starts out of sight and runs in from the right calling for help when the hero gets close, then strolls, pauses, and only breaks into a run when a monster is near, with speed easing in and out.
- Monsters no longer fall into the river: a walking monster turns back at the water's edge, and knocked-back monsters slide to the edge and stop.
- Three times the enemies: every wave on every map has 3× the original enemies, with up to 9 on screen at once (6 on the boss stage). The Goblin Chief remains a single boss.
- Ladders are wider and easier to grab, with a smoother, slightly slower climb and a gentle body sway.
- Boulders are drawn as weathered rocks with cracks, speckles, shading, and moss instead of flat blocks.
- Living backgrounds: trees sway in the wind on the meadows, jousting grounds, courtyard, and monastery; flickering torches light the courtyard, throne hall, and goblin camp; banners and stakes flutter; autumn leaves drift across the monastery.

## v0.11.2 — Double enemies
- Every wave in every map now spawns twice as many enemies (each enemy in a wave comes in a pair). The Goblin Chief boss is still a single boss.

## v0.11.1 — Potion guard
- Potions can no longer be drunk when they would be wasted: Health at full HP, Mana at full MP, Elixir when both are full, Stone skin while it is still active.
- A short notice ("HP already full", "MP already full", "HP and MP already full", "Stone skin still active") appears above the hotbar instead, and the potion is not consumed.

## v0.11.0 — Warrior skill motions
- All nine Warrior skills now have their own motions, Korean names and new descriptions: 자루 치기 (Bash: pull back, then a pommel strike that staggers the foe), 베기 (Slash Attack: shoulder-to-hip diagonal cut), 이연참 (Double Slash: cut, then a reverse cut along the same arc), 십자베기 (Cross Attack: two crossing cuts that leave an X, heavy hit at the centre), 강격 (Power Strike: wind-up, step in, overhead slam with hit-stop and screen shake), 회오리베기 (Whirlwind), 검기파 (Sword Wave: crescent projectile), 오러 블레이드 (Aura Blade: now a 9 s buff, +30% sword damage and +35% reach, glowing blade and a HUD bar), 검무 (Blade Dance: slash past, turn and launch the foe behind, then a long lunge).
- New tapered slash-arc and sword-trail effects, crescent Sword Wave, a stagger state for hit foes, afterimages on Blade Dance.

## v0.10.2 — Climbing and crouch art
- Climbing a ladder now shows the hero from behind, with a two-frame climbing animation (new art for all four classes).
- Crouching (hold ↓) now uses a real crouched pose for all four classes instead of a squashed standing sprite.
- 8 new sprite frames were generated on Higgsfield (about 6 credits); the file grew to about 13.5 MB because of the larger sprite atlas.

## v0.10.1 — Dash and crouch
- Double-tap ← or → to dash: a short burst forward with afterimages and speed lines. A dash carries you over water; in the air you get one dash per jump. Short cooldown.
- Hold ↓ on the ground to crouch. A crouched hero is a smaller target, so wasp stingers fly over your head. ↓ + Space drops down through a wooden plank.
- Tutorial and the help screen explain both.

## v0.10.0 — Side-view platformer, keyboard controls
- The game is a side-scrolling platformer again. The hero walks only left and right, and the stage scrolls to the right.
- Mouse play is removed: everything in play is on the keyboard (see Controls). The mouse still works in menus and the status window.
- ↑/↓ climb ladders, and holding ↑ attacks or casts upward. Attacks and skills have aim assist, and arcane arrows, fire bolts and ice bolts home in on nearby foes.
- Every area is a generated strip of ground with:
  - water gaps
  - low stone blocks
  - wooden ledges with ladders
  - a tower

  Treasure chests sit on the high platforms. Falling in water costs 12% HP and puts you back on the bank.
- Enemies come only from the front, from the sky (wasps) or out of the water (slimes), never from behind. Wasps hover above you and fire stingers. Ground monsters hop over blocks.
- Whirlwind (the Warrior's ultimate) now spins in place and hits both sides.
- The throne-hall side room of 1-3 is out for now, until there is side-view art for it.
- Backgrounds reuse the existing five side-view paintings with parallax, and the terrain is drawn in code. No new Higgsfield art was generated.

## v0.9.0
- Full skill trees for all four classes: Q at the top, two W, two E under each W, and one R per side. An R needs an E on the same side.
  - Warrior: Q Bash. Left (melee): Slash Attack → Cross Attack / Power Strike → Whirlwind. Right (ranged): Double Slash → Sword Wave / Aura Blade → Blade Dance.
  - Sorcerer: Q Magic Arrow. Left (fire): Fireball → Firewall / Fire Blast → Meteor. Right (ice): Ice Ball → Icewall / Iceblast → Icestorm.
  - Martial Artist: Q Tiger Rush. Left (melee): Rapid Fists → Dragon Kick / Iron Elbow → Hundred Fists. Right (ki): Ki Blast → Ki Wave / Spirit Orb → Ki Storm.
  - Summoner: Q Wolf Ring. Left (summons): Summon Wisp → Fire Spirit / Earth Golem → Spirit Legion. Right (beast forms): Wolf Form → Bear Form / Panther Form → Primal Beast.
- Every attack and skill now aims toward the mouse cursor in all directions (up, down, left, right, diagonals).
- The Sorcerer's basic attack is now a 3-hit staff melee combo, like the other heroes'.
- Ranged projectiles vanish after a set distance. Melee skills hit harder than ranged ones.
- Q skill costs changed: Bash 15, Magic Arrow 12, Tiger Rush 30, Wolf Ring 38.
- XP gain is ×4 for now, until XP is tuned.
- The Summoner's beast forms use placeholder art (a tinted, scaled hero sprite). No new Higgsfield art was generated.

## v0.8.9
- Mouse controls:
  - Right-click moves the hero to the clicked spot, walking around obstacles using the collision grid. Hold the button to keep following the cursor; a small marker shows the destination.
  - Left-click attacks toward the cursor. Three clicks make the combo, and it works in the air for the jump attack.
  - Arrow keys and all key bindings still work, and pressing a move key cancels the mouse destination.
  - Clicks on the status window, key settings and menus never move or attack, and the browser context menu is disabled on the game canvas.
  - The tutorial, key-settings subtitle and help text are updated.
- Jump fix: the hero no longer grows while jumping; only the height above the shadow changes.

## v0.8.8
- Villagers are smaller (adults about 0.8×, children about 0.6× and elders about 0.75× of their old size), so they no longer tower over the hero.
- Natural flee animation: each of the 10 villagers has a dedicated running pose (new art, about 7.5 credits) with stride bob, lean, squash and dust.

## v0.8.7
- Jump attack: press Space to jump, then F at any point in the air to play the class's slash in mid-air (all four classes). It hits enemies below without the height check (with a wider lane), knocks them up, leaves a short trail, and shakes the screen on landing. It used to fail silently because the air-to-ground height check rejected every target.

## v0.8.6
- Monsters hunt the fleeing villager first. While the villager is alive and not yet rescued, goblins, slimes and wasps path to the villager (using a second flow field) and attack them; wasps fire stingers at them.
- Aggro rule: a monster the hero hits switches to the hero for about 4 seconds, and a monster within 110 px of the hero also fights the hero.
- The villager now has 3 hit points, with a short invulnerability after each hit, so the player can intercept. "Rescued unharmed" needs full HP.
- Villager art: 10 still images chosen by the owner (men, women, children, elders), drawn with a bob, lean and flip.

## v0.8.5
- Warrior combo: the overhead wind-up frames whose blade left the source video are replaced, so the sword is always visible.
- Jump: the body now rises and falls over its shadow following the jump physics, with take-off and landing frames. Space works while moving.
- Giant Wasp: fires a ranged stinger instead of diving (telegraphed with "!", dodgeable with G, can miss) and keeps its distance.
- Treasure chests are placed only on reachable ground, with a margin from blocked cells.
- Collision fixes: on 1-4 the pond, the stream, the top-right terrace and the left pines are blocked; on 1-3 the battlements and top walls are blocked.
- New interior area: on 1-3, press Enter at the castle door ("Enter: go inside") to fight two waves in the Throne hall (new top-down map). Leaving returns you to the door, and the courtyard keeps its state.
- The treasure villager appears once per stage (in a random area from 1-1 to 1-4) and is one of 10 new villagers (men, women, children, elders).

## v0.8.4
- The hero no longer changes size while walking: the walk animation is scaled to the idle body height (the two clips were rendered at different figure sizes).
- The grass pocket above the curved fence on the wheat-fields map is walkable again.
- Meeting the rescued villager starts his thank-you line automatically, and the random box opens by itself. Enter still skips ahead.

## v0.8.3
- Warrior art: new idle and walk clips (Higgsfield, 50 credits) so he carries one greatsword. The old clips had drawn a second sword on his back.
- Jump and skill wind-up frames where the raised blade left the video frame are replaced by held frames, so the sword no longer appears detached in mid-air.
- The villager now starts on a fixed meadow spot near the path on each map and stays within reach of it while fleeing. He is unstuck after 1.5 s without movement.

## v0.8.2
- Space is Jump again (press F in the air for the jump attack).
- G is Dodge / slide: brief invulnerability, 10 s cooldown unchanged.
- The key settings screen, HUD hints, tutorial and help text are updated. A previously saved key layout that had Space as dodge is migrated automatically.

## v0.8.1
- Monsters now enter from each map's road entrances and gates (the nearest one at least 240 px from the player), never from random spots.
- Enemies path around cliffs, trees, walls and water using a flow field over the collision grid, and rush when they are far away.
- Any enemy that stops moving for about 1.5 s is moved to the nearest reachable cell.

## v0.8.0
- Top-down view. The five side-scrolling backgrounds are replaced by painted top-down maps (Higgsfield, 1344x752, shown at 1.4x).
- The camera scrolls in both directions. Cliffs, walls, trees, buildings and water block movement, using a 16px collision grid built from each map.
- Waves start on a timer instead of at a scroll position, and enemies appear around the player. After the last wave an EXIT marker appears; walk onto it to move to the next area.
- Characters, items, the status window and skills are unchanged.

## v0.7.1
- The treasure chest is drawn at about 40% of its v0.7.0 size, with the glow and opening burst scaled to match.

## v0.7.0
- Monsters now spawn from every side: from the front, from behind, from the far lane and from the near lane, with a dust burst when they appear on screen.
- New painted treasure chest (Higgsfield art) with closed and open states, an idle glow, and a burst of light and sparkles when opened.

## v0.6.0
- New Belt equipment slot, below the armor in the status window. Belts come in Normal, Rare and Unique for each class, with Higgsfield icons (84 items in total now).
- Potion capacity: 1 of each potion without a belt, 2 of each with a belt. The status window shows "Potions each", and the item comparison shows the change.

## v0.5.0
- Status window (S) rebuilt in a classic ARPG layout:
  - Left panel: Attributes (Strength, Dex, Life, Energy, with + buttons) and combat numbers (Damage %, Hit chance, Dodge, Defense, Max HP, Max MP, Speed).
  - Middle panel: the character, with equipment slots around the body (helmet at the top, necklace beside it, armor on the chest, gloves and rings at the sides, boots at the feet).
  - Right panel: the 16-slot bag.
- Item comparison: hovering a bag item or a worn item shows how every stat would change, in blue with + for increases and red with - for decreases. It shows both in the tooltip and next to the stat values.
- Dex now also raises dodge against enemy attacks.
- The villager dies from a single enemy hit, so protect him.
- Double-tap run removed.

## v0.4.0
- Status window (S) redesigned: Stats on the left, and on the right an equipment doll with slots for helmet, necklace, gloves, left ring, armor, right ring and boots around the character, plus a 16-slot bag. Click a bag item to wear it; click a worn item to put it in the bag. New items go to the bag when their slot is already taken.
- Skill tree moved to its own Skills tab; the Tab key (rebindable) switches tabs.
- Villager NPC with Higgsfield art (a frightened peasant boy). He now runs away from monsters and keeps moving instead of standing still, until rescued.
- Double-tap an arrow key (left or right) to run; release it to stop.

## v0.3.0
- Fourth class: Summoner (Higgsfield art)
- Equipment items in Normal, Rare and Unique rarities, with per-class icons for helmet, armor, necklace, ring, gloves and boots
- 1-2 treasure chests in every area
- Monsters and bosses drop items by chance
- Only one of each potion can be carried
- First-start tutorial with the Warrior
- Key settings screen

## Earlier versions
- v0.2.0: equipment slots, Space dodge, monsters spawn only ahead (changed in v0.7.0), villager rescue
- v0.1.2: attack origin fix
- v0.1.1: rename
- v0.1.0: first release
