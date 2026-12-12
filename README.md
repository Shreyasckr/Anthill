# Anthill — a living ant colony simulator

One self-contained file: `anthill.html`. No libraries, fonts, images, sounds or network access are needed.

## Launch
Save `anthill.html` anywhere and double-click it (Chrome, Edge, Firefox or Safari). The colony is already alive on first launch: 30 workers, 6 majors, the queen, 10 brood items (4 eggs, 3 larvae, 3 pupae), a starter tunnel and chamber, and one sugar grain near the entrance.

## Camera
- **Zoom:** mouse wheel (0.5× to 3×). The zoom centers on the cursor.
- **Pan:** right-drag, middle-drag, or hold Space and left-drag. On touch screens, drag with one finger and pinch to zoom.
- **Follow an ant:** select it with Inspect and press **Follow**. Esc or panning stops following.

## Placing food and water
- **1 Food:** sugar cube, sugar grains, apple, berry, watermelon, seeds, protein crumbs, or a large morsel (several ants carry it together). Pick Small, Medium or Large, then click or drag on the ground.
- **2 Water:** water droplet, moisten soil (click the ground or the underground soil), or a short rain shower.
- **3 Environment:** rocks, pebbles, leaves, twigs, grass, flowers, plants, mushrooms, and roots (roots go underground).
- **5 Remove:** removes food, water and decorations. Ants, brood and chambers are protected. Removing ants or brood needs a checkbox and a confirmation.

## Inspecting and observing
- **4 Inspect:** click an ant, brood item, food, chamber, tunnel or soil to see its live data: state, task, age, hunger, development, stored food and so on.
- **O Observe:** click a chamber to fly the camera to it, or click an ant to follow it.
- **View menu:** Cutaway, Underground focus (dims the surface) or Surface focus (dims the nest).
- **Trails (T):** shows the pheromone fields. Amber is FOOD (points toward food). Teal is HOME (points toward the entrance). Off by default.

## Speed and time
- **P:** pause/resume. **[ / ]:** slower/faster (1×, 2×, 4×, 8×).
- **Day/Night:** the 5-minute cycle (on by default). **Weather:** occasional gentle rain and clouds (off by default).
- One full day/night cycle counts as one simulated day.

## Saving
- **S / Save:** saves to browser storage. **L / Load:** loads from it.
- **Export:** downloads the colony as a JSON file. **Import:** loads one back. Some browsers block storage for files opened with `file://`. If that happens, Save automatically downloads a JSON file instead.
- Saves are versioned and checked before loading. A bad file is rejected and the current colony is left untouched.

## Other keys
H hide/show the interface · F photo mode (no editing; pan and zoom only) · R reset (asks first) · Esc closes, stops following, or leaves photo mode.

## Tuning
Every simulation constant is in the `TUNING` object at the very top of the `<script>`: population caps, speeds, task shares, pheromone deposit/evaporation, dig times, food values, development times, the day length and timestep. Species traits are in `SPECIES` and colony settings are in `COLONY`, both right below it. The source is split into marked sections (`// ===== BEGIN SECTION: js.behaviorCore =====` and so on) so each system is easy to find.

## How it works (short version)
- **Movement:** every ant steers against one shared position snapshot per fixed 60 Hz step. Moves are committed together, and rendering interpolates between steps.
- **Navigation:** underground, ants follow A* paths through dug cells. On the surface they follow the directional HOME and FOOD pheromone fields. Their own route memory is a fallback when a trail is weak.
- **Digging:** the colony plans chambers when it needs them (nursery, storage, waste, living space). It only digs cells next to existing tunnels, so the nest always stays connected. Each dug cell becomes a soil pellet that a worker carries out to the mound.
- **Work:** tasks are flexible. They come from colony needs combined with each ant's own traits and age. Young workers lean toward nursing and older ones toward foraging.

## Manual testing checklist
1. On first open, the colony is moving and the sugar grain gets found and carried in within about a minute.
2. Drop a sugar cube. Watch it get discovered, then turn on Trails to see an amber FOOD trail form and traffic build up. The cube loses crystal blocks as it's harvested.
3. Drop a Large morsel near the nest. Several ants gather, carry it to the entrance and split it into pieces.
4. Within a few minutes, workers start digging. Soil pellets come out and the mound around the entrance grows.
5. Inspect the queen and watch her lay eggs (about every 2–3 minutes). Nurses carry the eggs to the nursery.
6. At 4×–8×, follow a pupa until a pale new worker emerges and gradually darkens.
7. Turn on Weather or use Rain shower. Foragers head home, trails fade, and the ground darkens.
8. Save, change something, Load. Export, Reset, Import. The colony comes back exactly.
9. Photo mode (F) hides everything and blocks editing; Esc returns.

## Known limitations
- Only one species (garden ants) is implemented. Harvester, carpenter and leafcutter ants, aphid farming and rival colonies (stretch goals) are not included.
- The optional top-down surface view is not implemented. Observation uses the cutaway with focus modes and follow.
- Ants do not die of old age, by design for a peaceful default. Instead, the queen slows down as the colony nears the 300-ant cap.
- Temperature only changes the colors, as specified. It has no effect on survival.
- Winged males only appear once the colony passes about 120 ants, which takes a few hours of play (less at 8×).
- Performance was measured in a headless browser without a GPU. The simulation itself costs about 0.5 ms per step at 295 ants. Real frame rates depend on the machine's canvas acceleration.
