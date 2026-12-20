# Crossy Chicken

<p align="center">
  <img src="icon.svg" alt="Crossy Chicken icon" width="128" height="128">
</p>

Hop across silly worlds in a silly hat. Mind the cows.

**Crossy Chicken** is a single-file 3D arcade hopper built with [three.js](https://threejs.org/) and Web Audio for **Omarchy Game Vibes**. Guide your chicken across busy roads, rivers, train tracks, and stampeding bull trails to make it home to the coop — adapting automatically to your desktop's Omarchy theme.

## Features

- **6 Unlockable Worlds** (looping faster once you clear them all):
  1. **Old MacCluck's Farm** — tractors, turnip trucks, runaway hay bales, logs, lily pads, and stampeding bulls
  2. **Cluck York City** — taxis, number 9 buses, ice cream trucks, barges, and crates
  3. **Beaky Beach** — dune buggies, grumpy crabs, giant beach balls, surfboards, and life rings
  4. **Frosty Feathers** — snowplows, sledding penguins, giant snowballs, and ice floes
  5. **Cluckassic Park** — T-rexes, triceratops, safari jeeps, and turtles
  6. **The Moooon** — UFOs, moon rovers, flying moon cows, meteors, and satellites
- **9 Playable Chickens:** Henrietta, Chick Norris, Princess Lay-a, Count Cluckula, Robo-Rooster, Zom-beak, Big Bertha, Disco Drumstick, and **Rooster Jim** *(named for the song by Luke Bell, 1990–2022 — complete with a slung guitar and special farm & beach endings)*.
- **12 Hats:** No hat, Cowboy hat, Fancy top hat, Party hat, Wizard hat, Royal crown, Chef hat, Propeller beanie, Pirate hat, Viking helmet, Traffic cone, and Fried egg.
- **Pickups & Lives:** Collect corn (`+25` points) and golden eggs (`+50` points and `+1` extra egg, up to 5 lives).
- **Theme-Aware & Offline:** Uses Omarchy's live theme palette, synthesized Web Audio music/SFX, and embedded CC0/public-domain farm recordings.

## Controls

| Input | Action |
| --- | --- |
| **Arrows** / **WASD** | Hop (hold to keep hopping) |
| **Click** | Hop toward the clicked direction |
| **Space** | Start, next world, play again |
| **R** | Surprise me! (random chicken & hat on title screen) |
| **F** / **Gamepad A** | Flap (does nothing useful) |
| **X** / **Gamepad X** | Cock-a-doodle-doo! |
| **Gamepad** | Stick or D-pad to hop, **A** play, **Y** surprise, **Start** pause *(Steam Controller supported)* |
| **Esc** / **P** | Pause, resume, or return to Game Vibes |
| **Q** *(while paused)* | Back to Game Vibes |
| **M** | Mute / unmute sound |
| **?** | Controls & credits |

## Installation

### Omarchy Menu

Open the Omarchy menu and go to:

**Install → Gaming → Game Vibes**

Then paste:

```text
https://github.com/aronbohl/omarchy-crossy-chicken-game
```

### Omarchy CLI

```bash
omarchy games vibes install https://github.com/aronbohl/omarchy-crossy-chicken-game
```

Once installed, open **Game Vibes** from the app launcher (`Super + Space`) or launch it directly:

```bash
omarchy games vibes launch crossy-chicken
```

### Updating or Removing

```bash
omarchy games vibes update crossy-chicken
omarchy games vibes remove crossy-chicken
```

## Credits

- **Rooster Jim** is named for the song by Luke Bell (1990–2022).
- Embedded real audio recordings (CC0 / public domain):
  - Hen alarm calls by roboroo (`freesound.org/s/494613`)
  - Hen & rooster by alys (Wikimedia Commons)
  - Cow by felix.blume (`freesound.org/s/163727`)
  - Hereford bull by TheKingOfGeeks360 (`freesound.org/s/827111`)
  - Hooves by C-V (`freesound.org/s/583261`)
