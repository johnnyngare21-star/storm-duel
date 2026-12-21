# Storm Duel

A pirate ship battle in the browser, built with Three.js in a single HTML file. You sail a brigantine through a night storm with one cannon. After 30 seconds an enemy ship comes out of the fog. Sink it before it sinks you, or before the sea does.

![Two brigantines trading cannon fire in a night storm](docs/battle.gif)

## Play

Open `index.html` in a desktop browser with WebGL 2. There is nothing to install or build.

You need an internet connection, because Three.js (0.170.0, from jsDelivr) and the fonts (from Google Fonts) load from the web.

- **You win** if the enemy sinks or capsizes.
- **You lose** if your hull reaches zero or you capsize.

## Controls

| Key | Action |
| --- | --- |
| A / D | Rudder |
| W / S | Set or reef (reduce) sail |
| Q / E | Turn the yards to trim the sails |
| T | Let the mate trim for you, on or off |
| Space | Fire |
| ↑ / ↓ or mouse wheel | Gun elevation |
| ← / → | Swing the gun, up to 15° each way |
| F | Haul the gun to the other side |
| C | Gunner's view |
| Drag | Look around |
| P or Esc | Pause |
| M | Mute |

On touch screens, on-screen buttons cover the main controls.

## How to survive

- **Aim with the ship.** The gun fires out of the side, so turn until the enemy is beside you, then fine-tune.
- **Watch the dotted arc.** It shows where the shot will land, already allows for the enemy's movement, and turns red when it will hit.
- **Reef in a gust.** Full sail with the wind on your side can roll you over.
- **Trim to the green line.** On the sail dial, line up the yard with the green line for the most drive.

## Screenshots

**Lining up a broadside.** The red arc and ring mean the shot will hit.

![Side view of both ships with the red aiming arc on the enemy hull](docs/broadside.jpg)

**The gunner's view**, looking out across the deck.

![View from the deck past the crew to the enemy ship](docs/gunner.jpg)

**Capsized**, with wreckage drifting off.

![The capsized ship lying on its side among floating wreckage](docs/capsized.jpg)

## How it works

- **Ocean:** one table of eight Gerstner waves drives the water's shape, its shading and the ship physics.
- **Ships:** each hull is a rigid body held up by 21 buoyancy points that read the wave surface. Roll, pitch, heave and capsizing all come from that.
- **Sailing:** the sails act as a flat plate in the apparent wind, so trim, leeway and heel follow from the wind angle.
- **Enemy:** it uses the same physics as you, with two advantages: extra speed when far away, and a hull that is harder to tip over.
- **Fog:** ray-marched through generated 3D noise, and lit by the moon, lightning, lanterns and muzzle flash.
- **Textures and sound:** all generated in code.

The game lowers its own graphics quality if it runs slowly, so the first few seconds may stutter.

## Changing it

All the code is in `index.html`. Useful places to start:

- `WAVES`: length, steepness and direction of each wave
- `TUNE`: how strongly the wind tips the ship
- `TIERS`: the graphics quality steps
- `captain()`: the enemy's tactics and aim
- `window.stormDuel`: a handle for experimenting from the browser console

## License

[MIT](LICENSE). Three.js is also MIT licensed and is loaded separately, not included here.
