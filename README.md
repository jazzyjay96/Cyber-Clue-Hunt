# Cyber Clue Hunt

Cyber Clue Hunt is an adult-friendly, browser-only 2D dual-perspective educational cybersecurity game that combines the intuitive simplicity of search-and-find puzzles with interactive office-based incident response. The current playable release is v2.12, committed to main.

## Game concept

Choose Cartoon or Realistic visual mode, one of five playable main characters and any one of three special abilities, then play as a cyber investigator exploring a retro cartoon or cinematic realistic 2D office with interactive cubicles, a connected data center and server rooms, using the Office Exploration concept: an elevated isometric-style third-person view with walkable aisles, visible characters, workstations and a manager station. Seven cubicle-led missions progress from easy to increasingly challenging, with interactive Packet Tracer-inspired fictional network graphs, monitors and simulated malware that may bounce between cubicles or travel along network links. Investigate connected workstations, switches, routers and servers without using real traffic or proprietary simulator assets.

The core mission loop is:

1. Select Cartoon or Realistic mode, one of five main characters, any one of three special abilities and Timed or Untimed mode; explore the office in third person.
2. Enter a cubicle mission and transition to an eye-level first-person 2D scene.
3. Inspect network graphs or workstation clues, follow suspicious activity and capture the simulated malware while avoiding distractions from an rotating human workplace distractions.
4. Walk to the physical evidence case, pick it up, carry it through the office and hand it to the manager.
5. Document the threat using a simplified STIX intelligence card and simulate sharing that intelligence via TAXII.
6. Receive an antivirus or appropriate response item.
7. Physically carry the response back to the original affected workstation and apply it; no teleportation.
8. Return to third-person office exploration when the mission ends (proposed default).

## Mission progression and scoring

| Mission | Questions |
|---|---:|
| 1 | 4 |
| 2 | 5 |
| 3 | 6 |
| 4 | 7 |
| 5 | 8 |
| 6 | 9 |
| 7 | 10 |
| **Total** | **49** |

Each mission increases in conceptual difficulty. Track correct answers per mission and cumulatively out of 49, separately from the number of questions answered. Questions are integrated into the investigation and response gameplay.

**STIX (Structured Threat Information Expression)** is a standardized language and format for representing cyber threat intelligence. **TAXII (Trusted Automated Exchange of Intelligence Information)** is an application-layer protocol for exchanging that intelligence. They are not malware types or antivirus tools. All threats and responses in this game are fictional simulations.

## Mission timers, boss and lives

- Timed or Untimed mode is selectable. The first timed mission lasts three minutes, subsequent missions have increasing time budgets, and the seventh/final boss mission lasts 7–10 minutes. Exact increments are adjustable.
- Seven rotating workplace interruptions (one at a time) require the player to choose a response before continuing.
- Players start with four lives and can never exceed four. Completing a task within its allotted time earns one extra life, capped at four. Exact timeout penalties and task granularity remain design decisions.

Every character earns extra time for qualifying item deliveries to the manager in Timed mode, regardless of ability or correct-answer count. The bonus amount remains adjustable. Untimed mode has no countdown.

## Visual modes and playable characters

Choose between original retro cartoon art inspired by late-1980s/early-1990s cel animation and cinematic realistic 2D art. Both modes share the same maps, controls, questions, difficulty, lives, scoring and abilities. Character designs are original, not official television characters.

Proposed adult investigator roster: Dex Carter (security analyst), Roxie Volt (incident responder), Milo Static (hardware specialist), Tasha Trace (digital investigator), and Jett Byte (network technician). Each has matching cartoon and realistic appearances. See the master prompt for detailed design descriptions.

## Character abilities

All five playable characters can independently select any one of the three approved special abilities at game setup. No ability is tied to a specific character. Each unlocks after three correct answers:

- **Boss Distraction:** Redirect the distracting coworker to a plausible office task for 10 seconds.
- **Mission Assistance:** Receive assistance completing mission steps.
- **Express Delivery:** Gain increased walking speed when traveling to the manager's office.


No additional special abilities are planned. All 15 character/ability combinations are valid. All characters retain access to the same educational missions and scoring system.

## v2.3 foundation

- Smooth non-pixelated cartoon and realistic environments, consistent character identities, visible workstation cables and expanded office with non-mission cubicles.
- Continuous walking with camera follow, physical evidence pickup and transport, proximity-gated handoffs, return to the original workstation.
- Human workplace interruptions replace the octopus in v2.4. All seven missions and 49 questions remain.

## Approved v2.4 additions

- Full-body character selection and original 2.5D character art/movement in both styles; animated cooling fans and optional ambient audio.
- 49 distinct contextual question scenes; no changes to scored question counts or physical navigation state.
- Interactive human manager with face, dialogue, and evidence/response handoff stages.
- Seven cycling human distractions with mandatory dialogue responses, one at a time, replacing the octopus. Optional chat costs time only in Timed mode; interruptions are not scored.

## Approved v2.5 animation revision

Original articulated 2.5D walking, alternating limbs, knee/elbow flexion, grounded feet, direction changes and carrying poses in both styles. Retain all v2.4 gameplay and the original character designs. The walk-cycle reference is inspiration, not a licensed game asset.

## Approved v2.6 revision

- Refine original articulated 2.5D walking using the specified anime walk-cycle reference; visible server-room cable with a two-second stumble and safe recovery.
- Four hearts persist across the entire run. Wrong scored answers and timed timeouts each cost one; completion restores one, capped at four and once per mission. Zero hearts ends the run. Imperfect mission results may be retried, preserving health and the best completed score, without farming rewards.

## Approved v2.7 revision

- Relaxed low-knee everyday walking, subtle arm/hip motion, grounded feet and original 2.5D rendering.
- Cohesive realistic full-body characters in setup and gameplay, with matching proportions and lighting rather than cutout portraits.
- Distinct contextual interactive event for each of 49 questions, preserving game state and physical navigation.
- Full three-second cable trip, fall, bracing and standing recovery without losing hearts or inventory.
- All v2.6 mechanics remain. Requirements approved; playable v2.7 release must be verified separately.

## Approved v2.7 revisions

Relaxed low-knee walking, cohesive realistic character bodies and selection, distinct question events, and full cable fall/recovery. Implemented and verified in the v2.7 release.

## Project goals

- Make cybersecurity approachable for adults, students and beginners without childish presentation.
- Teach through movement, discovery, capture and meaningful interaction rather than passive lectures.
- Deliver a small, reliable, playable experience within a limited development timeframe.
- Favor free and open-source development technologies, original or appropriately licensed assets, and minimal dependencies.
- Keep the project easy to maintain and collaborate on.

## Design documentation

Read the [Master Game Development Prompt (v2.7)](docs/MASTER_PROMPT.md) for the complete eleven-section design template, confirmed requirements, proposed decisions, scope priorities and acceptance criteria.

## Development status

**v2.12 playable browser release committed on main. Public GitHub Pages deployment is not confirmed.**

Web browser delivery is required, with responsive 2D gameplay on mobile phones, tablets and computers using compatible browsers, touch and keyboard/mouse controls. No native apps, app-store releases or installable packages are planned. Free/open-source development technologies remain required; HTML5 is proposed. The Office Exploration visual direction is approved: player-selectable retro cartoon or realistic, movie-like 2D office, data center and server room scenes, with isometric-style third-person exploration and eye-level first-person interactive missions. Seven missions and correct-answer tracking are required. The exact framework, controls, question content, final character artwork and proposed identities, delivery bonus duration, exact timer increments and life-loss rules, and other implementation details remain open. The team has authorized implementation.

## Getting started

Open or download [index.html](index.html), the complete self-contained v2.7 HTML/CSS/JavaScript game with embedded original assets. It runs locally in a compatible browser without installation. For a public website, enable GitHub Pages in Settings → Pages → Deploy from a branch → main → / (root) → Save. The expected Pages URL is https://jazzyjay96.github.io/Cyber-Clue-Hunt/ once GitHub successfully deploys it. This URL has not yet been verified live. Automated Chromium regression tests passed all seven missions and 49 questions, both visual styles, all five character movement rigs, persistent hearts, retry score/reward integrity, full restart and cable stumble/avoidance. The walk cycle is an original procedural refinement; the linked animated GIF could not be previewed directly.

## Collaboration

Use GitHub issues and pull requests to propose changes and track work. Keep suggestions aligned with the master prompt and use fictional or sanitized educational examples rather than sensitive data or real malware.

## License

Project code and original materials are licensed under the [MIT License](LICENSE). Third-party assets or dependencies remain subject to their respective licenses.

## v2.7 release verification

The exact standalone playable game is [index.html](index.html), blob `72d5cdbc8949f29294d6a1695e6ade4c851ce793`. Chromium automated checks passed all seven missions, a 49/49 score, 49 distinct question events and evidence displays, seven workplace interruptions, physical collection and manager handoff routes, persistent hearts/retries/restart, full three-second cable fall/recovery and avoidance in both modes, timed rewards/penalties, keyboard input and mobile-width layout. Simulation tests suppress repeated redraws during long routes; a manual playthrough remains useful. The realistic character renderer is an original shaded 2.5D rig with retained face textures, not full 3D photorealism. The exact animation reference GIF was not directly previewable. Public Pages deployment could not be verified.

## v2.8 release — December 30, 2026

Realistic home-screen selection now uses the five original intact character pictures, rather than animated body previews. Gameplay models, Cartoon Mode and mission mechanics remain unchanged. The standalone build is [index.html](index.html), verified blob `e955feb3eaf986736cbf65b30a6d73fcbc239a3a`. Focused Chromium tests passed all five image loads and selections, starting both modes, retention of the gameplay rig, mobile-width layout and no JavaScript exceptions. Full mission regression was not rerun for this setup-only update. Public GitHub Pages deployment is not verified.

## v2.11 release — Realistic investigator visibility fix

The approved integrated full-body realistic investigator artwork now appears in the office. The missing SVG texture reference from the local v2.10 build is fixed. Original main-screen portraits and Cartoon Mode remain unchanged. The tested standalone build is [index.html](index.html), blob `7802528dd5d754bf4fec529b5a2ea13dd5eb04c0`. Focused Chromium checks verified all five character textures, rendered dimensions, walking and falling poses, and Cartoon Mode launch with no JavaScript exceptions. Full mission regression was not rerun; the characters use 2.5D textured artwork rather than fully rigged 3D. Public Pages deployment is not verified.

## v2.12 release — Shared walking animation

All five realistic investigators use the same Walk25 gait pose as Cartoon Mode, applied to their approved full-body textured mesh rather than replacing their faces or clothes. Character selection and mission rules remain unchanged. Verified game blob: `7d80afd97337bf72fd6145a53c85ec3f6e073c71`. Focused Chromium checks passed all five standing, walking and falling poses and Cartoon Mode walking, with no JavaScript errors. Motion is adapted to 2.5D artwork rather than exact full 3D animation. Full mission regression and live Pages deployment were not verified.
