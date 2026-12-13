# SHAPATERZ: Road to AI Baithak

A single-file, 60-FPS HTML5 Canvas 2D arcade motorbike game set on the streets of Karachi, Pakistan. Ride a 2024 Candy Red Honda CG 125 across Shahrah-e-Faisal from Malir Halt to the AI Baithak event at Colabs, DHA Phase 5 (10.0 KM) while dodging Minimax AI-controlled traffic, broken roads, and managing your petrol tank.

## Live Architecture

Everything runs natively in a single self-contained [index.html](index.html) file using HTML5 Canvas 2D, modular ES6 classes, and the Web Audio API with zero external asset dependencies.

## Route and Checkpoints

The 10.0 KM Karachi route progresses through five checkpoints within a 120-second timer:

1. **0.0 KM** - Malir Halt / Shahrah-e-Faisal (Start)
2. **2.5 KM** - Drigh Road & NASTP Flyover
3. **5.0 KM** - Karsaz & Nursery Bridge
4. **7.5 KM** - Baloch Colony & Korangi Road
5. **10.0 KM** - Clifton / DHA Phase 5 - Colabs (Finish)

The title screen displays a Karachi coastline vector briefing map, and the in-game HUD includes a live minimap and top route progress bar.

## Core Functionalities

### 1. Minimax AI Traffic Controller
- Powered by `AIMinimaxController` using Minimax with Alpha-Beta Pruning (`depth = 3`).
- Evaluates the 4-lane highway ahead of the player and picks tactical actions (`STAY_LANE`, `SWERVE_LEFT`, `SWERVE_RIGHT`, `BRAKE_CHECK`) for Chinchi rickshaws while guaranteeing at least one open navigable lane.
- Live AI evaluation score and visited node count appear in the top HUD pill (clickable to toggle AI decisions).

### 2. Pre-Rendered 2.5D Sprites (`SpriteFactory`)
All vehicles and road props are pre-rendered onto offscreen `<canvas>` buffers before the game loop begins:
- **2024 Candy Red Honda CG 125**: Glossy Candy Red tank with black/gold/white wing stripe, black-and-chrome right-side exhaust silencer, twin chrome rear shocks, `KHI-2024` plate, glowing tail-light, and a helmeted rider with turn lean and wheelie animations.
- **Chinchi Rickshaws**: 3-wheeler rear silhouette with truck-art panels, black canopy, twin tires with mudflaps, and blinking taillights.
- **Karachi W-11 Mini-Buses**: Wide rear-view bus with truck-art floral panels, roof luggage rack, rear window grille, metallic bumper, and brake lights.
- **Road Hazards and Pickups**: Wrong-way oncoming bikes, broken road patches and open manholes flanked by orange-and-white striped warning cones (with an approaching road warning banner), Cutting Chai cups, and PSO Petrol canisters.

### 3. Petrol, Integrity, and Crash System
- **Petrol Gauge (`E` to `F`)**: Drains continuously while riding and faster during Nitro Boost. Collect PSO Petrol canisters to refuel (`+42%`) or the bike stalls with an out-of-petrol screen.
- **Cutting Chai Pickups**: Restores `+20%` bike integrity and `+35%` Nitro.
- **Near-Misses and Heat**: Passing closely beside traffic triggers near-miss score bonuses, combo multipliers, and lights up the 5-star Heat indicator.
- **Shattered Helmet Visor Crash Screen**: Fatal collisions stop the bike immediately, render spiderweb glass cracks across a dedicated visor overlay with a synthesized glass-shatter sound effect, and display the exact crash cause alongside distance covered toward Colabs DHA Phase 5.

### 4. Built-In Web Audio and Custom MP3 Support
- **Procedural Soundtrack**: Web Audio API synthesizer generating a looping bassline, synth melody, and tabla/dholak-inspired percussion, paired with a speed-reactive CG 125 engine hum and synthesized SFX (horn, impact thud, chai chime, refuel chime, and glass shatter).
- **Custom Track Uploader**: Click `UPLOAD (.MP3)` in the top HUD to play any local audio file from your device, alongside Play/Pause and Mute controls.

## Controls

### Desktop (PC)
- **A / D** or **Left / Right Arrow**: Steer between lanes
- **W / Up Arrow**: Accelerate / Nitro Boost (drains Nitro and extra Petrol)
- **Shift**: Pop a wheelie for bonus points
- **S / Down Arrow**: Brake
- **Spacebar**: Bunny-hop jump over potholes and open manholes
- **P / Esc**: Pause or resume
- **M**: Mute or unmute audio

### Mobile and Touch Devices
Touch controls appear automatically on touchscreens or viewports `<= 900px` wide (and can be toggled on desktop via the `TOUCH UI` button in the top bar):
- **LEFT / RIGHT** (bottom-left): Hold to steer
- **BRAKE** (bottom-right): Hold to slow down
- **JUMP** (bottom-right): Tap to bunny-hop over potholes and manholes
- **NITRO** (bottom-right): Hold for Nitro wheelie boost

Multi-touch is supported so you can steer with your left thumb while braking, jumping, or boosting with your right thumb.

## Running Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/Erenjudas/shapaterz.git
   ```
2. Open `index.html` directly in any modern browser, or serve the folder locally:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080/index.html`.
