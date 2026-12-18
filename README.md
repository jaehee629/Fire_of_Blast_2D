# Tale of the Flame Mountain

*Formerly "Fire of Blast". The repository name is unchanged.*

A side-scrolling 2D action platformer in a single HTML file: open `index.html` in a browser, or play it on GitHub Pages if Pages is enabled.

## Controls
- ← / →: move on the ground (double-tap to dash, ground only). Your jump direction is set at take-off; the arrows do nothing in the air
- ↑ / ↓: climb ladders (hold ↑ to attack or cast upward)
- ↓ on the ground: crouch (↓ + Space drops down through a wooden plank, ↓ + F is a low thrust)
- F: attack (press 3 times for the combo)
- Space: jump (press F in the air for the jump attack)
- Q / W / E / R: skills
- 1-4: potions
- T: status window
- Enter: confirm / talk
- Esc: pause
- K: key settings (every key can be rebound; settings are saved in the browser)
- F1 (or Backspace): close the tutorial
- Tab: switch Status / Skills tab
- The mouse works only in menus and the status window

## What's new in v0.19.6 — Village, Troll boss, world map, music, saves
- Stage 1 monsters drop gold.
- Village hub Emberwick between Stage 1 and Stage 2:
  - Weapon shop and jeweler with buy and sell, plus a gear compare panel.
  - Church: potions and a blessing.
  - Inn: rest, and 3 save slots.
  - Hidden market with 6 mini-games: coin flip, high/low dice, flame slots, shell game, wheel of fortune, high card.
  - All village art, and the Stage 2 monster and boss art, was made on Higgsfield.
- Stage 2, six areas, with Venom Spider, Werewolf, Cursed and Elder Tree Spirit, Gargoyle, Rock Golem, Ogre and Black Knight.
- New Stage 2 boss, the Troll, with three forms: it heals itself, pounds the ground and throws boulders, and each revival is stronger and faster.
- Walkable dark world map with fog and branching paths (press N in a stage to open it).
- Monsters jump water gaps.
- Music for each boss form and a Stage 2 background track, in the `music\` folder. M or the on-screen button toggles music. The `music\` folder must sit next to `index.html`.
- Save and load at the inn: three save slots. A save keeps your class, level, stats, skills, gear, bag, potions, gold, the jackpot and your world-map progress. Loading puts you back in Emberwick at the inn door.
- Continue (L) on the class select screen loads your latest save.
- Saves live in this browser's storage. Opening the game in another browser, or clearing site data, starts without them.
- The music button sits at the top right on the class select screen so it no longer covers a card.

## v0.19.5
- Hidden market games use Higgsfield art: a felt table for each game, gold coins, bone dice, a brass slot cabinet with real reel symbols, wooden cups and a ball, a red-black-gold wheel, and playing cards.

## v0.19.4
- The world map is now walkable. After a stage's boss, a small figure of your hero stands on the map in the dark. Walk the roads with the arrow keys; the dark lifts around your lantern and along the roads you have walked, so new roads and places appear only when you reach them. Press Enter at a place to go in. You can walk back along roads you know. Places not built yet say so when you reach them.

## v0.19.3
- Music from Jaehee, in the music/ folder next to index.html (keep the folder with the game):
  - Goblin Chief: goblin_king_1.mp3 ("The Goblin King's First Form"), then goblin_king_2.mp3 ("Goblin Court March") after he transforms.
  - Stage 2 areas: stage2_forest.mp3 ("Forest Replies").
  - Troll: troll_1.mp3 ("The Troll's First Form") in its first form, troll_2.mp3 ("The Shape-Shifting Troll") after the 1st and 2nd revival, troll_3.mp3 ("Threefold Mutation") in the final form.
  - Stage 1 areas and the village keep the built-in track.

## v0.19.2
- Sell items: at the weapon shop or the jeweler press ← or → (or click Sell) to switch to selling. Every item in your bag is listed with its price; shops pay 40% of what they charge. The list scrolls when the bag holds more than 8 items. Equipped items are not sold; take one off in the status window first.

## v0.19.1
- Weapon shop and jeweler: your character panel sits on the left. It shows what you wear in that slot, the item you are looking at, and every stat before and after (damage, strength, dex, energy, life, HP, MP, defense, speed) with the change in green or red.
- Buying an item equips it at once; the one you wore goes to your bag.

## v0.19.0
- World map with fog. Stages are places on a branching road (1, 2, 2-1, 2-2, 3, 3-1, 3-2, 3-3, 4, 4-1, 4-2, 5). After a stage's boss you reach a fork and pick a road without knowing where it leads; places you have not been to stay hidden in fog. Press N in a stage to look at the map.
- Stages 1 and 2 are playable. The other places open as they are built; choosing one now lifts the fog and says it is still being built. Their names are placeholders.
- Area titles now read "Stage 2 · Area 1" so they don't clash with side-path names like 2-1.
- Monsters jump over water toward you when they can clear it, and still hop over low blocks. They back off only from gaps too wide to jump.
- Music button (bottom right, above the potions, and on the class select screen): click to turn music on or off. M still works and the choice is remembered.

## v0.18.0
- Gold: every monster drops coins (bosses drop a pile that flies to you). Your gold shows under the life bar.
- Emberwick village sits between Stage 1 and Stage 2 (Higgsfield art). Walk to a door and press Enter:
  - Weapon shop: a new Weapon slot. Three weapons per class (+10% / +25% / +45% damage and a main stat).
  - Jeweler: rings and necklaces in Normal, Rare and Unique.
  - Church: Health, Mana, Elixir and Stone skin potions, and a full-heal blessing.
  - Inn: rest (full HP and MP), stew, and free rumours about the road ahead.
  - Hidden market (the dice sign in the alley): coin flip, high or low dice, Flame slots with a growing jackpot, shell game, wheel of fortune, high card. Bets from 10 to 500 gold.
  - The EXIT at the right end of the village leads to Stage 2-1.
- Stage 2 boss is now the Troll. It regenerates, eats to heal (a heavy hit breaks the heal), and revives three times. Each form has more life, hits harder, moves faster and adds moves: leap slam (form 2), shockwave stomp and double smash (form 3), boulder rain (final form).

## v0.17.0

Stage 2.

- After the Goblin Chief, "Stage 1 clear" now continues to Stage 2 (Enter), with your level, items and skills kept.
- Six areas in the order of Jaehee's pictures: 2-1 Valley village, 2-2 Forest ruins, 2-3 Harbor town, 2-4 Swamp village, 2-5 Moonlit forest, 2-6 Thorn Keep (boss arena).
- New monsters: Venom Spider (lunging bite that poisons: 2 damage every 2/3 s for 4 s, never below 1 HP), Werewolf (fast melee), Cursed Tree Spirit (slow, long reach, doesn't flinch), Gargoyle (flies and spits stone shards), Rock Golem (slow, tough, knocks you down).
- Mini-bosses keep turning up inside the waves of every area: Ogre and Elder Tree Spirit, with their own life bar, name and an entrance banner.
- Stage 2 boss: the Black Knight in the Thorn Keep (swing, charge, leap slam, phase 2; calls werewolves, spiders, a golem and a gargoyle at half life).
- Monster damage grows 5% per area level above 6.
- Realistic Higgsfield sprites for all eight (atlas keys mp, mv, me, my, mr, mO, mT, mK) from the art thread are included; a monster without its own sprites would fall back to a tinted Stage 1 monster.

## v0.16.9

- Monsters no longer tumble into the water: they sense the edge a body-width ahead and back away at once, and hits, knock-ups, the chief's stagger push and his charge all stop at the water's edge.
- A monster that still ends up in the water climbs out on its feet and walks away from the edge instead of lying down.

## v0.16.8 — Martial Artist punch, punch, kick

- The Martial Artist's basic combo is redrawn with new Higgsfield sprites: a straight left jab, a right cross, and a tall standing roundhouse kick as the finisher. He stays upright through the whole combo; the old spinning back kick and the crouching finish are gone.

## v0.16.7

- Martial Artist basic combo is now punch, punch, then a standing roundhouse kick as the heavy finisher (was jab, kick, uppercut). The matching upright sprite frames come from the art thread.

## v0.16.6

- Sorceress and Summoner skill cooldowns are now fixed: Q 5 s, W 10 s, E 20 s, R 30 s (Warrior and Martial Artist unchanged).
- The skill bar shows the seconds left on each cooldown, and the dark cooldown overlay now drains correctly for long cooldowns.

## v0.16.5

- Sorceress and Summoner skills recharge 30% slower (W/E 1.5 s → 1.95 s, R 10 s → 13 s; Q still has no cooldown).
- The Sorceress's basic attack is now Magic Missile: a short-range (about 200 px), gently homing magic bolt; the third hit of the combo fires three missiles in a spread.

## v0.16.4

- The Sorceress jumps about 10% lower (jump peak about 172 → 154 px).

## v0.16.3

- Fix: summons (skeletons, mages, both golems) ignored every monster that arrived in a wave, so they stood behind the hero. Wave monsters kept a spawn flag that never counted down; it now does. (This also lets touch damage from wave monsters work as intended.)
- Summons engage any monster within about 760 px of the hero, including ones just off screen.
- With no monster around, skeletons and golems walk ahead of the hero to lead the charge; skeleton mages stay just behind.

## v0.16.2 — Real art for the forms and summons

- Werewolf, Bear and Polar Bear forms, and the Skeleton, Skeleton Mage, Earth Golem and Fire Golem summons, are now drawn with Higgsfield-made sprites (idle, walk, three-hit combo or attack, and hurt animations) instead of the procedural placeholders. The art is in the detailed painted style of the heroes: real bone skeletons, weathered cloth, mossy rock and molten lava.
- Known limit: the Panther form keeps its procedural look.

## v0.16.1

- Summons jump: they hop across water and pits to the far bank, jump up steps and onto ledges, and fall off edges like the hero (one that falls in the water reappears beside you).
- Summons are aggressive: they go after any monster on screen near you on their own, prefer monsters that threaten you or them, keep their target, run in when close and strike as soon as they reach (melee reach raised so they hit first).

## v0.16.0

Summoner rework.

- Left tree (summons that fight until destroyed): **Summon Skeleton** raises one skeleton warrior per skill level (Lv 3 = 3); **Skeleton Mage** casts homing bolts from range (1 per 2 levels); **Earth Golem** is a tough tank (20 s or until destroyed); the ultimate is now **Fire Golem** (20 s or until destroyed), and monsters standing next to it keep burning.
- Summons have their own life bar. Monsters target a summon that is clearly closer than the hero, their swings and thrown axes / magic hit summons, and a summon whose life runs out is unsummoned. Recasting replaces the summons of that kind at full life.
- Right tree: **Werewolf** (speed: +0.1 move speed and faster swings per level, more damage per level), **Bear** (power: +15% extra damage per level, takes 30% less damage), ultimate **Polar Bear** (45% less damage). Werewolf, Bear and Polar Bear now stand upright. Panther Form is unchanged.
- The forms and summons use procedural placeholder art; Higgsfield sprites can be dropped in under the atlas keys form_wolf, form_bear, form_beast, pet_skel, pet_mage, pet_golem and pet_fgolem.

## v0.15.2 — Select screen text fits
- Character select: the cards are a little taller and the class description wraps to the card width, shrinking its font if needed, so the text no longer spills below the card.

## v0.15.1 — Facing fixes
- Removed a leftover debug key: V mirrored every sprite, so after an accidental press the hero (and monsters) looked the wrong way and the arrows seemed reversed.
- Skills that turn the hero around (two-way slashes, spins) now restore the original facing when they end or are interrupted by a hit, so you no longer come out of them facing backward.

## v0.15.0 — Cheaper Warrior and Martial Artist skills
- Warrior and Martial Artist skills cost about 1/5 of before (minimum 3) to fit their 10 starting MP. Warrior: Q 3, W 5, E 7-8, R 14. Martial Artist: Q 6, W 5, E 7-8, R 14. Skill levels still make them 8% cheaper per level. Sorcerer and Summoner costs are unchanged.

## v0.14.9 — Starting MP per class
- Starting max MP: Sorcerer and Summoner 50, Warrior and Martial Artist 10 (was 100 / 150 / 100 / 140). Skill costs and MP regeneration are unchanged for now, so the Warrior and Martial Artist cannot cast any skill at the start.

## v0.14.8 — 50 starting HP
- Every class now starts with 50 max HP (was Warrior 210, Sorcerer 140, Martial Artist 170, Summoner 160). Max HP still grows only from stat points: +5 per Life point, and +3 per Strength point for the Warrior.

## v0.14.7 — Monsters strike when you are close
- Any melee monster (goblin, slime, or an axe thrower up close) that already has you within striking distance attacks right away: it no longer waits for its turn or backs off, its cooldown is capped very short and the wind-up is about half as long. Monsters farther away still use the smarter positioning (waiting their turn, flanking).

## v0.14.6 — Warrior Strength adds HP
- Warrior: every point of Strength (from stat points or gear) also adds +3 max HP, on top of +5% damage.

## v0.14.5 — Slower levelling
- Experience is cut to 1/10 of before (multiplier 4 → 0.4): slime 4, wasp 6, goblins 6, Goblin Chief 104. The level curve is unchanged. Clearing all of Stage 1 now gives about 766 XP, which is Lv7.

## v0.14.4 — Crouch fixes
- Crouch-attacking is no longer an accidental shield: the low thrust still damages (and never misses), but it no longer cancels a monster's swing or stuns it for long, so monsters hit you normally while you crouch. Monsters treat a crouching or thrusting hero as an opening. The thrust also takes a little longer to recover.
- The low thrust can hit monsters that are knocked down (keeping them down).
- Fix: the Martial Artist looked like he was crouching during a double-tap dash (his jump clip's tuck frame). The dash now uses his running stride.
- The level-up banner names the status key (T).

## v0.14.3 — Smarter monsters, Dex Martial Artist
- Fix: a monster that has already died can no longer be hit again, so summons and fast combos no longer juggle its body up into the sky.
- Smarter melee monsters (goblins and slimes): only the two nearest press the attack at once while the rest hold at mid range and shuffle, waiting their turn. Attackers spread to both sides of you when the ground allows (flanking), sometimes step back when you swing at them, and rush in to punish openings: landing, the end of your combo, or getting hit.
- Ranged goblins throw and cast more often while you are busy fighting, the axe thrower leads you when you move, and the shaman backs away faster when you close in.
- Touching a monster now hurts: walking into one costs a little HP (half its normal hit, 10 for the chief), then you get the usual brief invulnerability. Knocked-down, frozen or stunned monsters don't hurt.
- Martial Artist: damage now scales with Dex (+5% per point) instead of Strength, so Dex raises damage, dodge (+2.5% per point) and movement speed (+0.04 per point) together.

## v0.14.2 — Fairer leap slam
- The Goblin Chief's leap slam now hits 90% of the time if you are inside the red landing circle when he lands (jumping inside it does not save you). Anywhere outside the circle it always misses. A lucky escape shows "Dodged!".

## v0.14.1 — Ranged goblins
- Goblin Axe Thrower (orange-skinned goblin): keeps about 240 px away and lobs spinning hand axes in an arc. Up close it still swings its club.
- Goblin Shaman (purple goblin): keeps its distance, glows while casting, and fires a slow magic orb straight at you. It has less HP than a normal goblin.
- Both appear from the end of Stage 1-1 onward, mixed into the existing waves of Stages 1-2 to 1-4 and the throne hall.

## v0.14.0 — Ground control, low thrust, real trees
- The tutorial text now wraps inside its box, so the long last tip is readable. F1 closes the tutorial.
- Dodge (G) is removed, with its HUD cooldown bar and tutorial step.
- No steering in the air: the direction you hold when you jump is the direction you fly. Arrow keys and double-tap dash do nothing in the air.
- Crouch + F is a low thrust at knee height instead of the standing combo.
- The warrior's jump attack is an overhead chop straight down instead of a rising slash.
- Trees are drawn with a tapered, shaded trunk, branches and a leaf crown lit from the upper left.
- Fix: picking the Sorcerer, Martial Artist or Summoner on the select screen now starts that class (the first run used to force the Warrior for the tutorial).

## v0.13.3 — No more drowning, bigger Icewall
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
