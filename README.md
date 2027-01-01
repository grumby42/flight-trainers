# flight-trainers

Single-file, offline-capable HTML flight-training tools. GitHub Pages serves them over HTTPS, which phone motion sensors require.

| File | Tool |
|---|---|
| `index.html` | Landing page |
| `archer-trainer.html` | Archer control-surface trainer (CFI) |
| `twin-trainer.html` | Twin: Vmc and critical engine (MEI) |
| `panel-trainer.html` | Six-pack and compass errors (phone sensors) |
| `compass-errors.html` | Whiskey compass errors (standalone) |
| `pc-pocket-trainer.html` | P/C Pocket Trainer: commercial ASEL checkride prep for the PA-28-181 (FAA-S-ACS-7B, POH VB-2960) |
| `duck-glide.html` | Duck Glide: 3-D engine-out glide and accuracy-landing game, phone tilt controlled (8 worlds, replay) |
| `taxi.html` | TAXI: airport surface-operations and ATC readback game (taxi clearances, hold short, runway crossings, IFR clearance copy, non-towered ops, vectors and an ILS intercept). KMQJ and KIND layouts are from OpenStreetMap contributors (ODbL). Training aid, not for navigation. |
| `maneuver-3d-viewer.html` | Maneuver 3D viewer: lazy eight (right and left) and eights on pylons as rotatable 3D flight paths with a true-size PA-28-181 and CFI notes at each step |
| `pivotal-altitude-sheet.html` | Pivotal altitude planning sheet for eights on pylons: upwind, crosswind, downwind and entry-heading values; prints on one page |
| `media/` | Track animations (GIF) of the lazy eight and eights on pylons, rendered from the P/C Pocket Trainer CFI demo flights |

**P/C Pocket Trainer notes**
- Add `?selftest` to the URL to run the built-in invariant checks on-device.
- CFI WALK-THROUGH (menu item 3): a simulated CFI takes each commercial maneuver (20, including turning and first-indication stall variations) through DEMO, STEPS, ORDER, LINKS, FULL and SOLO. Pitch, bank and angle-of-attack limits are locked until SOLO. Every step is tagged ACS, POH, AFH or TECH.
- PYLON LAB (menu item 4): eights on pylons flown on the real geometry with wind. SEE IT cases (including the handbook's find-pivotal-altitude descent), DEMO, TRAIN, CHECK, ERRORS (the CFI makes an error, shows the symptom, then fixes it) and SPOT IT (name the cause). Ride scoring for smoothness.
- HORN DRILL (menu item 5): four stall-warning exposure drills.
- DIVERT + LOST (menu item 6): decision drills for ACS diversion and lost procedures. DIVERT works a fresh scenario in cockpit order (turn, heading, groundspeed, time, fuel, one judgment call). TAS 110 kt and 10 gph are round drill figures, not POH numbers.
- SPIRAL LAB (menu item 7): the steep spiral flown over the ground with wind, so radius about the point is shown and scored. ACS V.B gives no number for constant radius; the 200 ft spread is a training target. Airspeed is easier to hold here than in the airplane.
- CFI WALK-THROUGH landings measure the touchdown from a specified point: 0 to 200 ft beyond it for the normal landing (ACS IV.B), 0 to 100 ft for the short-field (IV.F); the soft-field distance is shown and not graded. The runway is not drawn; a PATH bar and a distance readout stand in for it.
- ENGINE-OUT LANDING: glide now matches POH Fig 5-39 (1.87 nm per 1,000 ft at 76 KIAS) and is scored on landing in the chosen field with best glide held within 10 kt (ACS IX.B). There is no flare or flap in this drill, and field boxes are touchdown targets, not landing distances.
- CHECKRIDE SIM: answer order is shuffled (the right answer used to be the top row every time), the diversion is always asked, and the emergencies follow the Pilot 100i POH checklists, including a complete electrical failure in place of a vacuum failure.
- DECONSTRUCT drills (the single-skill exercises under each commercial maneuver): all 32 were measured. Seven could not be reached or finished and six passed with no control input; both are fixed. Steep-turn, pylon, power-off 180 and spiral drills now turn at the coordinated rate and glide at the POH ratio, and the power-off 180 aim-point drill teaches the slip, not stretching the glide. For the chandelle and lazy eight, DECONSTRUCT opens the CFI walk-through at its STEPS stage, which flies them on the measured flight model.
- CHECKRIDE SIM emergencies for the Pilot 100i now include PFD failure and ADAHRS failure (POH 3.5e) alongside engine failure, smoke in cabin and complete electrical failure.
- GROUND OPS: 23 questions on engine start, the ground check, the before takeoff check, shutdown and securing, from POH section 4.5 and ACS areas II and XI. The 16 Pilot 100i checklist questions are asked only when that airplane is selected.
- `pc-pocket-trainer-user-guide.pdf`: an 8-page guide to getting the most from the trainer (set-up, what each menu item is for, the practice ladder, session plans, and what the app cannot teach). Its footer names the build it describes.
- Quiz result screens: an explanation that does not fit now ends with "B: READ ALL" and B pages through it. Engine-instrument questions on the Pilot 100i no longer include carburetor or vacuum scenarios.
- CFI PRACTICE AREA calls 11 air-work tasks cold, with stalls in six examiner-style variations. Chandelle, steep turns, lazy eight and eights on pylons in COMM. MANEUVERS and the practice area use the walk-through and the Pylon Lab.
- Free flight: Settings → TILT YOKE turns the phone into a yoke. Turn it like a wheel to roll; tilt the top away from or toward you for pitch. The d-pad left/right buttons become rudder pedals.
- This is a ground-based cognitive training aid. It does not replace flight instruction, the POH, or the ACS.

**Duck Glide notes**
- Worlds: Zephyr Valley (Air Work drills + scenic soaring), straight-in, power-off 180 (0 to +200 ft), mountain spiral at 6,800 ft density altitude, short field over pines (0 to +100 ft), lava caldera, Rainbow Tunnel (thread a warp tunnel, break out through clouds), Crosswind County (real runway, random gusty crosswind, power-off 180, scored on drift and nose alignment), 3-island hop, Engine Out! (random failure from cruise) and Cloud Kingdom (Zen free flight).
- Lessons: each world has a mastery ladder; stages pass on repetition (3 in a row or 3 of last 4), and the checkride needs 2 in a row. Air Work (best-glide hold, trim, slow flight, approach & flare at altitude) unlocks Mallard Meadow, which unlocks the rest.
- Fix-it drills: recurring errors (too fast, hard, long/short, drift, crab, off the trail...) are logged across flights; when one repeats in at least half of your recent flights, a drill isolates it — the autopilot flies the controls you have down and leaves you only the one to fix (pitch only, pitch below 30 ft, bank + rudder, or flaps + slip). Pass 3 in a row.
- "Is it you or the level?": every debrief checks the error against the level's demands — energy budget vs what the duck can burn, float distance, where you crossed 20 ft, gusts, and crosswind vs the airplane's maximum demonstrated value. Bread trails end at an aim point about one float-distance short of the spot.
- Logbook: every flight, crash and drill is recorded on the device; Export JSON (full history, for analysis), Export CSV (one row per flight), and Import (merge onto a new device).
- Instructor mode: build a scenario (world, duck, wind, failure height and cause, note) and share it as a link that opens straight into the briefing.
- Instruments: G1000-style speed and altitude tapes, CFI-duck wingman with spoken callouts, chase / duck-eye / tower cameras, and an approach-plate profile view (tap the minimap).
- Ducks: Mallard 172 (Cessna 172S numbers: Vg 68, about 9:1), Pintail Archer (Piper PA-28-181 numbers: Vg 76, about 10:1), Teal Cub (no flaps, so slip), Glider Goose (sailplane, airbrakes).
- Point-mass lift/drag physics with stall, ISA density, ground effect, flaps/slip drag, gusts, thermals and ridge lift.
- Model limits (read before using it with students): Mallard numbers match the Cessna 172S POH at 2,550 lb (Vg 68, Vs1 48, Vs0 40 KIAS, about 9:1, approach speeds 65 / 63 / 61 KIAS). Speeds are shown as KIAS with no instrument or position error. The stall horn sounds about 5–6 kt above stall. There are no pitch dynamics or flap balloon. Rudder creates real sideslip (side force and drag), so crab and wing-low crosswind technique works, but there is no yaw/roll coupling or gear cornering. Water stands in for a runway (not seaplane technique). Auto-trim is a game aid and is off for checkrides. The engine-out restart checklist follows the C172S POH order (airspeed 68, fuel shutoff ON, selector BOTH, aux pump ON, mixture RICH, ignition BOTH/START); failure causes are simplified. Tolerances follow the Commercial ACS (power-off 180: 0 to +200 ft; short field: 0 to +100 ft; slow flight just above the stall warning). The game supplements dual instruction and the POH; it doesn't replace them.
- Build `DUCK-YYYYMMDD-HHMMZ` is stamped in the menu, pause and results screens and in the page's meta tags.

## Self-hosted libraries (`vendor/`)
No page loads code or fonts from a CDN. `vendor/` holds three.js r128 (MIT), Leaflet 1.9.4 (BSD-2-Clause), and the Oswald and Share Tech Mono fonts (SIL OFL), taken from their npm packages with licences alongside. The panel trainer still fetches map tiles and METARs at run time.

## Review status
All trainers had a CFI / DPE / FAA-style content review on 2026-11-23 (build 2026-11-23T18:54:31Z for the four smaller tools). They are concept demonstrators with tuned magnitudes: use the POH/AFM and the ACS for numbers.
