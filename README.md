# Cinder

A planet for **Stalwarts**, a co-op tower defence game that is still being made. Black ash under a sulphur sky, two missions: **The Long Road**, one winding road with a
heavy convoy on it, and **Three Gates**, where they come from the west, the north and the east.

![Cinder](preview.jpg)

## Play it

On the phone: **Hire pilot**, then **Add planet**, type this repo's `owner/name` and tap **Download**.
It works for a player on their own (no crew, no headset yet), and it stays on the phone for playing without internet.

## Make your own

A planet is a public GitHub repo with these files at the top. It holds data and pictures only, never code.

| File | What it is |
|---|---|
| `planet.json` | everything about the planet, at most 64 KB |
| preview pictures | shown on the mission card: one for the planet, and one for each mission that wants its own |
| a ground and a path picture | square and seamless, repeated every 7 metres or so |
| a globe picture | the planet seen from space |

Pictures are JPEG or PNG, at most 3 MB and 2048 pixels a side. You name them in `planet.json`, and you may leave any of them out.
Copy this repo's `planet.json` and change it. When something is wrong, the game says what.

### The planet

- `format`: `2`. (Planets written as format 1, with one mission on two paths, still open.)
- `name` (up to 16 letters), `about` (up to 80).
- The globe seen from space, one of two ways:
  - your own picture, named as `globe` under `pictures`: a flat map of the whole planet, exactly twice as wide as it is high
    (2048 x 1024 is the largest). Its left and right edges meet, so make them match. The top and bottom rows shrink to the poles.
  - no picture: the game paints one from `color` and `seed` (0 to 9999, which sets the shapes of the land and clouds).
  - `color` also tints the air around the planet either way.
- `pictures`: the file names of `preview`, `ground`, `path` and `globe`.
- `look`: the colours of the whole planet, see below.
- `missions`: one to four. All of them can be played from the start.

### A mission

- `name` (up to 20 letters), `about` (up to 60), `difficulty` 1 to 5 (only shown, it changes nothing).
- `preview`: its own picture for the mission card, if it has one.
- `map` and `waves`, see below.
- `look`: only what is different here. What you leave out is as on the rest of the planet.

### `map`

In metres. The reactor always stands at x 0, z 0. **x** grows to the east (-55 to 55), **z** to the north (-8 to 84).

- `paths`: one to four ways for the machines on the ground. This changes how a mission plays more than anything else.
  - `name`: up to 8 letters. The waves use it, and the player reads it on the radar.
  - `points`: 3 to 14 of them, from the door to the reactor. The game adds the last stretch into the reactor.
    A path is 60 to 260 metres long. Doors are at least 14 metres apart, and paths may meet on the way.
- `air`: where torpedoes fly in from.
- `posts`: exactly three places for the Mech: west tower, east tower, forward bunker. `height` is above the ground there, `facing` is in
  degrees (0 north, 90 east). The command deck behind the reactor is always there too.
- `pads`: up to 16 places for turrets. They need about 3.5 metres to a path and 5.5 to each other. Leave them out, as Cinder does,
  and the game places them along the paths.
- `hills`: 0 flat to 2.5 steep. `hillsX` and `hillsZ` pick another stretch of hills.
- `ridge`: the crest of a rock ridge, 2 to 8 points, or leave it out.

### `look`

Colours are written like `#D8C478`.

- `skyTop`, `skyHorizon`, `skyGlow`, `clouds`, `sun`, `lightAbove`, `lightBelow`, `fog`
- `sunFrom` (0 north, 90 east), `sunHeight` (8 to 90 degrees), `fogAmount` (0 to 3)
- `ground`, `path`, `rock`: tints; `#FFFFFF` leaves the pictures as they are
- `plants`: 0 bare to 1 green all over, and `leaves` for their colour

Red is the enemy's colour in the game, so keep it out of the ground.

### `waves`

Up to 6 waves, 60 groups in all and 80 enemies in one wave. Each group is one kind of enemy on one path:

- `wave`, `lane` (the name of a path, or `air`), `enemy`, `count` (1 to 40)
- `start`: seconds after the wave begins
- `every`: seconds between two of them

Enemies: `Drone`, `Stinger`, `Crusher`, `Phantom`, `Burrower`, `Mender`, `Aegis`, `Exploder`, `Harbinger`, `Colossus`, and `Torpedo` (only on `air`).

The pictures here were made for this planet with an image generator.
