# Backlog

Ideas and follow-ups, roughly in the order they seem worth doing. Each feature
gets a spec in `docs/superpowers/specs/` before work starts; tick or delete
entries here when they land.

## Next up

- [x] **Cat boss** — done: `docs/superpowers/specs/2026-10-03-cat-boss-design.md`;
      a big cat asleep in a rock cave 40 m ahead of the spawn, drops bones and a
      whisker.

## Next features

- [ ] **Night spawns** — skeletons spawn near the player after sunset and
      crumble at dawn, so the day cycle drives difficulty. Torches are the
      counterpart (`DayCycle.phase`, `Skeletons`, `sunElevation` already exist).
      Retune with it: skeleton detect/lose ranges at night vs day, and day
      length (`CYCLE_SECONDS` = 150) once nights have content.
- [ ] **Planting seeds** — a key plants a seed; a sapling grows through scaled
      stages into a choppable tree. Closes the log → seed → tree loop (seeds are
      collected but useless today). Unit-tree geometry already scales per tree.
- [ ] **Building** — place log blocks / wall segments: placement preview, grid
      snapping, colliders, maybe persistence. Bigger subsystem; needs a spec.

## Smaller ideas

- [ ] Cave bed torch: a torch can be planted on the empty bed while the cat is
      away, and it then sleeps in the flame (`Torches.place` only refuses
      colliders). Also, the shelter reward is hard to observe because skeletons
      roam within ±25 m and lose the player at 14 m, so only a chase reaches the
      cave mouth (pair with "night spawns").
- [ ] Pond polish: make the water read as water (a sky-tinted surface and cheap
      animation that still lets the renderer idle; the basin, shoreline and
      transparency exist), and place a few ponds of different sizes instead of
      the single landmark one (`Ponds` already supports several; `POND` in
      `props.ts`, the keepouts for trees, boulders and torches, and the
      start-view visibility need revisiting).
- [ ] Fish: fish in the pond(s) that can be caught (a rod crafted from logs, or
      speared with the axe) and eaten to heal; a campfire could cook them for
      more. The pond exists (`ponds.ts`).
- [ ] Campfire: a larger stationary light crafted from logs, no lifetime, rests
      near it heal faster.
- [ ] Torch in hand: slot 3 holds a torch so the player carries light (the
      light pool would need one reserved slot).
- [ ] Particles: wood chips on a chop, stone chips on a boulder hit and dust
      when it crumbles, sparks on a torch, dust when a skeleton sinks. Keep them
      budgeted and `animating`-aware.
- [ ] Skeleton archers or a second enemy type using the existing `Weapon`
      interface.
- [ ] Shield / block on right click.
- [ ] Persistence: save inventory, the stone axe, torches, felled trees, boulder
      positions and time of day to `localStorage`; restore on load.
- [ ] Pause menu and a settings panel (mouse sensitivity, shadows on/off,
      key rebinding).
- [ ] Minimap or compass pointing home.
- [ ] Gamepad support via the Gamepad API.
- [ ] Weather: rain that dims the sky and drips off trees; wind that sways them.
- [ ] Grass and flowers: instanced ground foliage, budgeted so it doesn't cost
      the idle renderer anything.
- [ ] Craft something from whiskers (the cat's trophy has no use yet).
- [ ] Cat sleep pose with folded legs (today the rig sinks 0.3 m into the bed) and
      an eased settle back into it after a retreat (today it snaps).
- [ ] Make the cat a boulder `Blocker` for skeletons so a boulder can't be driven
      into it and shoved back the next frame.

## Draft ideas (unreviewed)

Brainstormed 2026-11-10; prune, then move the keepers up.

Goals and progression:

- [ ] Days survived: a day counter beside the clock and a summary on the game
      over overlay (days, skeletons, trees, whether Mittenz fell). Gives night
      spawns a score to push.
- [ ] Respawn instead of reload: wake at the house at dawn with the inventory
      dropped where you died (today `#restart` reloads the page).
- [ ] Sleep in the house: a key at the door skips to sunrise through the
      existing fast-forward, refused while skeletons are chasing. Gives the
      house a purpose.
- [ ] Objectives: a short checklist HUD (craft a bow, light a torch, upgrade
      the axe, fell the cat) so a new player knows what there is to do.
- [ ] Moon phases: a full moon every few nights with more spawns, a new moon
      darker with fewer; `DayCycle` already owns the moon disc.

Combat and enemies:

- [ ] Graveyard: a landmark the night skeletons climb out of, so spawns have a
      source and direction; smashing its headstones (boulder hit points) thins
      the nights. Pair with "night spawns".
- [ ] Pick up a skeleton's sword: a rare drop that unlocks slot 3 with the
      existing `Sword` (faster, shorter reach than the axe, useless on trees).
- [ ] Dodge roll: a short dash with invulnerability frames on a key, as a
      second answer to the pounce besides jumping.
- [ ] Fire arrows: arrow + torch recipe; the arrow carries an unlit glow (no
      pooled light) and a hit skeleton flees for a few seconds.
- [ ] Arrow recovery: arrows that hit the ground stay as pickups (`Projectiles`
      already reports `landed`), maybe with a chance to break.
- [ ] Mittenz rematch: the cat returns some days later with more health and a
      new move (a tail sweep, or kittens), so the boss bar gets reused.
- [ ] Befriend the cat: drop a fish by the bed instead of fighting; it then
      follows and swats skeletons. An alternative ending to the boss; needs
      "fish".
- [ ] Hit feel: a few frames of hit-stop and a small camera kick on axe hits
      and on taking damage, `animating`-aware.

World:

- [ ] Berry bushes: walk-up forage that heals half a heart, regrowing each
      morning; a reason to explore by day and a heal that isn't waiting.
- [ ] Tree variety: pines and birches from the same unit trunk with different
      crowns and yields, plus dead trees that give only logs. Draws must stay
      in the seeded stream.
- [ ] Stump regrowth: a stump sprouts again after a few days so the forest
      near the spawn doesn't run out (overlaps "planting seeds").
- [ ] Gentle hills: `Terrain.heightAt` already feeds every system, so rolling
      ground is mostly the ground mesh, the grid and the colliders' assumption
      of a flat plain. Large.
- [ ] Boulder puzzle: pressure plates near the cave that open a stash when
      boulders rest on them; uses pushing for something other than chipping.
- [ ] Cave stash: a chest behind the bed that opens once the cat is dead, so
      the fight pays out more than bones.
- [ ] Wildlife: fireflies over the pond at night (unlit points), birds that
      scatter from a felled tree, a rabbit that runs. Ambient only, budgeted so
      an idle scene still idles.

Crafting:

- [ ] Whisker bowstring: the whisker upgrades the bow to a faster draw or a
      higher top speed, one-time like the stone axe (answers "craft something
      from whiskers").
- [ ] Bone uses: bones pile up once the bow exists (arrows and torches take
      one each); bone-tipped arrows that hit for 2, or a bone fence segment
      for "building".
- [ ] Stone uses beyond the axe: a stone ring that makes a torch permanent, or
      stone-tipped arrows.

Presentation:

- [ ] Generative music: a sparse synthesised motif per time of day and a
      tension layer while the boss bar is up, through the existing `Audio`
      graph and mute.
- [ ] Touch controls: a virtual stick and attack/jump buttons, since the game
      is deployed and opens on phones.
- [ ] Title/help overlay: the controls on first load (dismissed by the first
      gesture, which also unlocks audio).
- [ ] Photo mode: a key hides the HUD and frees the camera.

## Tuning to revisit

- Cat eye halos (radius 0.175) sit mostly inside the 0.3 skull and the muzzle
  intersects the eyes; push the eyes out (~0.29) if the two red points read
  weakly from the spawn at night.
- `TORCH_INTENSITY` (9) and `LIGHT_DISTANCE` (9 m) against the night palette
  once more scenery exists.
- Torch crackle follows `torches.repellers`, so a torch crackles at full level
  through its 30 s fade-out and then cuts; fade the voice with the light if the
  cut is noticeable.
- Stone axe strength: damage 2 is 1.5× on trees (3 hit points → 2 hits), 2× on
  boulders and 1× on skeletons. Raising tree hit points to 4 makes it a clean
  2× on trees; hitting skeletons harder would make it one-shot them and skip
  the first-hit stagger. It also yields less stone per boulder (3 vs 5), and
  its grey head reads as duller than the steel one.
- Boulder layout: 10 boulders, the nearest ~17 m from the spawn and most
  38–62 m out, with only 2 inside the ±25 m skeleton roam area. Count, extent
  or a few placed in sight of the spawn may need raising (`BOULDER_COUNT`,
  `boulderSpots`).
- Boulder sounds (`stoneHit`, `crumble`) and `splash` are first-pass; `crumble`
  ignores `variation`, so every crumble is identical, and `splash` (peak 0.35)
  is louder than a footstep (0.25).
- Pond balance: a wading player (3 m/s) moves at a chasing skeleton's dry-land
  speed, so crossing water while chased doesn't gain distance; tune
  `WADE_SPEED_FACTOR`.
- Cat balance: 8 hits at a 0.75 s swing against a 1-heart swipe every ~1.9 s and
  2-heart pounces costs the player 3–5 hearts; `CHASE_SPEED` 5 vs the player's 6
  makes escape slow. Cave lumps (`cave.ts`) and the lintel height are by eye.
- The idle meow at 40 m sits at ~0.17 of its level before the positional bus
  gain; adjust the `catMeow` peak if it is inaudible or nagging from the spawn.
- `ARROW_HEIGHT` 1.6 vs the 1.5× cat rig: the body capsule tops out at ~1.85 m,
  so an arrow at the head height of an awake cat can miss a body that is visibly
  there; raise it if arrows feel unfair after the browser check.

## Small code follow-ups

- `Colliders.resolve` allocates its default `{}` options on every call; hoist a
  constant.
- `Boulders.chip` targets the mesh position, which trails the collider by a
  frame after a push (at most ~0.1 m); read the collider instead.
- `boulderSpots` has no attempt cap; fine while the world is seeded, but an
  over-constrained layout would loop forever.
- The `boulderSpots` keepout test stub ignores its margin, so a boulder's
  margin against the water isn't pinned (use `contains: (x, _z, m) => x < 10 + m`
  and assert `s.x - boulderRadius(s.scale) >= 10`); one torch test hard-codes a
  3 m spacing instead of deriving it from `TORCH_SPACING`.
- The cat's retreat budget assumes full `RETREAT_SPEED`; wading or sliding
  along trunks eats into `RETREAT_GRACE`, so a long detour could sleep it short
  of the bed. The stuck-behind-the-cave test only asserts it fell asleep, not
  that the budget path ran (assert it is not at the bed to pin that).
- Untested paths in `collision.test.ts`: a boulder wedged between two statics
  after `MAX_PASSES`, `pushes: false` combined with blockers, and the
  free-push fixed point.

## Known cosmetic limitations

- A trunk straddling a torch rim can push a skeleton back inside the light on
  the collider pass (bounded by `MAX_PASSES`; accepted).
- Nothing in the codebase disposes three.js materials or geometries on removal
  (`drops.ts`, `skeletons.ts`, `torches.ts`); fine at current object counts,
  revisit if churn grows.
- A blocked chaser stands still at a torch rim but keeps facing the player; a
  pacing or hesitating animation would read better.
- The camera has no collision: it clips through trunks and the house, more
  often when zoomed out.
- Boulders: a tree beats a boulder when both are in reach of a swing (priority
  is skeleton, tree, boulder), so a boulder beside a tree is hard to chip. A
  boulder pushed into a corner or against a trunk can wedge permanently, and
  skeletons can drift boulders out of useful places.
- Boulders slide over planted torches and ground drops (neither has a collider),
  and arrows pass through them.
- Shoving a boulder can squeeze a skeleton into a trunk or wall, as shoving a
  skeleton directly already could (the player stays authoritative).
- A boulder's collision radius is 0.9 × scale against a ~1 × scale mesh, so
  characters clip about 0.1 m into the rock.
- Dropped items ignore the pond: they rest at y = 0, so bones from a skeleton
  killed mid-pond hover above the water. Boulders follow the basin floor but
  don't tilt or roll on the slope. When a boulder is pushed onto the pond wall
  near the rim, the rock stays level while the floor falls away, showing a gap
  on the downhill side.
- At or below ~20 fps one knockback step can exceed a small boulder's contact
  distance and carry the player past its centre.
- The cave's shadow pops in when the player comes within the ±40 m shadow
  frustum; the mound is 42 m from the spawn, so it is visible without a shadow first.
