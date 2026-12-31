# MASTER GAME DEVELOPMENT PROMPT
**Version 2.12 | Authorized Development | 2026-12-30**

**Status:** Implementation authorized. The team has requested a revised playable browser build. The latest approved v2.12 requirements supersede conflicting earlier proposals.
**Interpretation:** Required = confirmed by the team; proposed = recommended but adjustable; TBD = not decided. Optional features must not delay the minimum playable release.

## 1. Role and Mission

Act as an experienced game developer, game designer, UI/UX designer, and quality assurance engineer.

Your mission is to design, develop, test, and deliver a complete, polished, playable game based on the requirements below once implementation is authorized. Prioritize simplicity, reliability, usability, and efficient execution while minimizing the need for additional user prompts.

## 2. Game Vision

- **Game title:** Cyber Clue Hunt.
- **Game concept:** Browser-only, mobile-friendly 2D dual-perspective interactive office investigation game using the approved Office Exploration visual concept: elevated isometric-style third-person office exploration before and between missions, with first-person workstation and manager interactions and third-person physical travel during active missions. The player selects a visual mode, one of five original playable main characters and one of three special abilities, then explores a cartoon or cinematic realistic office with cubicles, a data center and server rooms, investigates interactive network topology graphs, identifies and captures simulated malware, delivers it to a manager, receives an antivirus or other appropriate response item, and returns to the original affected cubicle to resolve the incident.
- **Purpose of the game:** Teach cyber threat detection and the distinction between STIX and TAXII through meaningful interaction.
- **Target audience:** Adults, cybersecurity beginners, students and professionals; no prior cybersecurity knowledge required.
- **Game genre:** Educational 2D, dual-perspective investigation, hidden-object and capture-based mission game.
- **Desired player experience:** Adult-friendly and engaging, with the intuitive simplicity of a childlike search-and-find game. Make players feel like cyber investigators, not classroom quiz takers.
- **Estimated gameplay duration:** TBD; prioritize a short, complete experience.
- **Primary objective:** Complete seven increasingly difficult cubicle missions by identifying, capturing, documenting, sharing and resolving simulated threats, and track correct answers across 49 educational questions.
- **Games or concepts for inspiration:** Rosebud Cyber Clue Hunt (https://rosebud.ai/play/cyber-clue-hunt), search-and-find puzzles, cinematic office environments, and simplified network topology visualizations inspired by Cisco Packet Tracer; create original assets, code and content rather than copying protected material.

## 3. Scope and Game Mechanics

- **How the game begins:** Required: present a character selection screen with exactly five playable main characters before the office missions begin. The player chooses Cartoon or Realistic visual mode, one of five characters, any one of the three approved special abilities independently of character, and Timed or Untimed mode before entering the office in third person. Start with four lives, the maximum. Proposed: then spawn in the office with a brief objective and intuitive movement/interact instructions.
- **Core gameplay loop (required):** Choose visual mode -> choose one of five main characters -> choose one of three special abilities -> choose Timed/Untimed mode -> explore office in third person -> enter/start a cubicle mission and transition to first person -> inspect the cubicle, its network graph/monitor or linked data center/server room -> identify suspicious malware -> chase/capture the visual threat -> deliver it to the manager -> perform a simplified STIX documentation and TAXII sharing step -> receive antivirus/response item -> return to the original affected location -> apply the response and complete the mission -> return to third-person office exploration.
- **Player actions and controls:** Required: control a visible character in third-person exploration and use first-person controls during active missions, move between cubicles, inspect clues, capture/collect malware, interact with manager, carry response item and remediate the correct workstation. Required: playable with touch on mobile and keyboard/mouse on desktop, without requiring hover or a physical keyboard. Proposed desktop controls: WASD/arrow keys, interact key or click; mobile: virtual directional pad or tap-to-move and touch interaction. Exact bindings TBD.
- **Rules:** The captured entity is a fictional representation, not real malware. Capture alone does not complete a mission. Remember the original infected cubicle even if the threat moves elsewhere; the matching response must be applied there. STIX describes intelligence and TAXII exchanges it; neither is a type of malware nor an antivirus. Provide clear feedback for invalid interactions and allow correction.
- **Challenges or obstacles:** Different cubicle missions; malware may bounce or move between cubicles. Interactive graphs/monitors display simulated network devices, connections, moving packets or indicators of suspicious activity. Malware can visibly bounce among cubicles or travel along simulated network links; players investigate and capture it. Players distinguish suspicious clues from harmless distractions. Threat movement and challenge complexity should remain approachable.
- **Scoring system (required):** Record correct answers per mission and across the full game. Question counts increase by one per mission: 4, 5, 6, 7, 8, 9 and 10, totaling 49. Display correct answers out of the current mission total and cumulative correct answers out of 49; track answered count separately from correct count. Proposed: score one point for a correct first submitted answer, zero for an incorrect answer; give explanatory feedback and allow learning retries without inflating the score. Extra action points and achievements are optional.
- **Levels and progression (required):** Exactly seven distinct cubicle missions arranged from easy to increasingly difficult. Start with four questions in mission 1, add one per subsequent mission, and end with ten questions in mission 7. Proposed: sequential mission unlocking after completion, not perfect scores, to support learning and ensure a predictable difficulty curve.
- **Winning conditions:** Resolve assigned incidents by completing the required capture/report/response/return loop.
- **Losing conditions:** Untimed mode has no countdown-based failure. Timed mode has increasing mission time budgets. Proposed: timeout costs one life and permits retry while lives remain; at zero lives show game-over/restart. Other life-loss triggers and retry scoring remain TBD.
- **Replayability:** Proposed restart and optional randomized clue placement or threat routes.
- **Mandatory features (P0):** Browser-only mobile-friendly 2D gameplay with free/open-source implementation; seven progressively harder missions with exactly 49 total questions, per-mission and overall correct-answer tracking; exactly five selectable playable main characters, a functional character selection screen, and exactly three special ability types freely selectable by any character, two selectable visual modes (Cartoon/Realistic), a shared item-delivery time bonus for all five characters, selectable Timed/Untimed mode, increasing mission timers, a recurring eccentric boss distraction and a final boss level (7–10 minute timer), four starting lives with a maximum of four and timely task-completion life rewards; third-person office exploration, first-person active missions and reliable perspective transitions; multiple interactive cubicles with different missions, a data center and server room environment; equivalent retro cartoon and cinematic realistic 2D scenes; interactive Packet Tracer-inspired network graphs/monitors and other clues; at least one moving/bouncing malware encounter; threat identification and capture; manager delivery; interactive, accurate STIX/TAXII learning; receiving and returning an antivirus or appropriate response item; resolution at the original affected location; clear mission feedback and completion.
- **Optional features (P1):** Hints, additional malware varieties, richer animations, extra action-based points/achievements, sound effects, randomized clues, additional difficulty options.
- **Features explicitly excluded:** Passive-only learning; quiz-only gameplay; juvenile presentation; unnecessary complexity; paid dependencies; real malicious code or live threat transmission. Proposed MVP exclusions: multiplayer, accounts, external services, online leaderboards and large additional maps.

### Office Exploration gameplay layout

- **Required:** The Office Exploration concept is the primary gameplay environment, not a static menu or background. Include a modern office with cubicles depicted in either selected visual style, a data center zone and server rooms, linked as part of the same navigable workplace. The chosen character physically moves through the office; players can inspect cubicle workstations, pursue and capture moving simulated malware, visit the manager, and return to the original affected workstation.
- **Proposed:** An expanded elevated/isometric-style office map with unobstructed aisles, a clearly visible manager desk, contextual interaction indicators and readable threat movement. Provide seven cubicle-led missions with workstations linked to data center/server room areas where appropriate. Keep the total at seven missions, not seven plus additional rooms. Suggested themes appear in the mission progression table; exact theme assignments and floor plan remain adjustable.
- **Implementation:** Use original or appropriately licensed assets inspired by the earlier visual reference; no external template file has been supplied or licensed for direct reuse. Required: 2D rendering using free/open-source development tools. Use an isometric-style 2D office map for third-person exploration and eye-level illustrated 2D scenes for first-person mission interactions. Require continuous player-controlled physical navigation through the shared office floor; do not substitute instant scene jumps or simulated delivery buttons. Do not require a 3D engine or 3D assets.

### Dual-style environments and network investigation

- **Required:** Office cubicles, a data center and server rooms with both adult-friendly retro cartoon and movie-like realistic 2D artwork. Include desks, monitors, server racks, networking equipment and lighting appropriate to the setting. Render third-person exploration in an elevated/isometric-style 2D view and first-person missions as interactive eye-level scenes with realistic perspective.
- **Required:** Use a simplified Packet Tracer-inspired interactive topology concept in relevant missions. Represent fictional workstations, switches, routers and servers as connected nodes; illustrate ordinary and suspicious traffic with distinguishable symbols and motion. Players inspect nodes and links, follow visible clues, identify the simulated malware, and capture the suspicious entity. Integrate the existing 49 questions naturally into these tasks.
- **Required:** The player carries captured malware (a safe fictional token) to the manager, documents threat intelligence using STIX and simulates sharing it through TAXII, receives the appropriate antivirus/response item, and physically navigates back to the original affected location to apply the response. Track original source separately from current malware position.
- **Proposed scope control:** One connected workplace map, reusable 2D room scenes, and a reusable interactive topology component; use a small fictional network rather than a full network simulator. Cubicles act as mission entry points; data center and server rooms support increasingly challenging missions without creating additional campaigns.
- **Excluded:** Real network access, actual packet capture, real malware, Cisco Packet Tracer dependency or copied proprietary interface/assets. Network behavior is an educational simulation with original assets and code.

### Dual-perspective gameplay and camera transitions

- **Required:** Support third-person office exploration before entering a mission and first-person gameplay during missions. Preserve the approved Office Exploration visual style and selected character identity.
- **Proposed default flow:** A deliberate mission-start interaction switches to a first-person view from the selected character's eye level. Use first person for workstation investigation, capture, manager reporting and remediation; use third-person movement for evidence pickup, the outbound manager trip and the return trip, preserving the same character and position. The player may explore freely in third person between missions. A manual perspective override during missions is optional and not yet approved.
- **Required continuity:** Preserve player identity, position, mission progress, inventory, original infected cubicle, captured threat and response item through camera transitions. Avoid duplicate mission starts or lost progress. In first person, make workstations, threats, interaction prompts and navigation readable and usable; the player's full avatar need not be visible.
- **Proposed accessibility:** Brief non-disorienting transition, adjustable look sensitivity if mouse-look is used, no mandatory camera shake, and clear instructions for each view. Exact controls, field of view, transition animation and rendering technology remain TBD.

### Seven-mission progression and scoring

| Mission | Questions | Proposed theme | Proposed difficulty |
|---|---:|---|---|
| 1 | 4 | Basic malware identification | Introductory |
| 2 | 5 | Suspicious network activity | Easy |
| 3 | 6 | Threat indicators and evidence | Easy to intermediate |
| 4 | 7 | STIX documentation | Intermediate |
| 5 | 8 | TAXII intelligence sharing | Intermediate to advanced |
| 6 | 9 | Correlating threats across cubicles | Advanced |
| 7 | 10 | Complete incident-response scenario | Most challenging |
| **Total** | **49** | | |

- Required: increase question count and conceptual difficulty with each mission, using interactive questions tied to clues, capture, reporting and remediation instead of a standalone quiz.
- Required: record each question outcome once, prevent duplicate scoring, preserve results through perspective changes, and show mission and final summaries (correct/total, with an overall score out of 49).
- Proposed: display current question number, correct count, and mission number; provide short corrective feedback and a review of missed questions. Allow retries to learn without changing first-attempt scores; starting a new game resets the score. Exact question content and retry policy remain adjustable.

### Mission timers, boss and lives

- **Required:** Offer Timed and Untimed modes. Timed missions start at three minutes in mission 1 and have increasing base time budgets in later missions; final boss level has a seven-to-ten-minute budget. Untimed mode removes countdown pressure while preserving the full educational content and scoring.
- **Proposed schedule:** Mission 1 = 3:00, 2 = 3:30, 3 = 4:00, 4 = 4:30, 5 = 5:00, 6 = 6:00, 7 (boss) = 8:00. Exact increments and final boss duration within the approved range remain adjustable. Show a readable countdown during timed missions and stop it when the mission ends.
- **Required boss concept:** A recurring eccentric, chaotic distraction character, potentially an octopus, interferes with the player during missions. The final mission is interpreted as the boss level within the existing seven-mission structure. Proposed playful octopus antagonist may interrupt with visual distractions, temporarily block nonessential paths or create harmless decoys; never permanently obstruct required tasks or conceal essential answers. Escalate distraction complexity as missions progress; keep adult-friendly art and no flashing effects.
- **Required shared delivery time bonus:** In Timed mode, every playable character gains additional remaining mission time upon a qualifying item delivery to the manager's office, regardless of selected ability or number of correct answers. Proposed +15 seconds per unique qualifying delivery; amount and frequency remain adjustable. Prevent duplicate bonuses for the same item. In Untimed mode do not introduce a countdown or time reward. Display the added time when awarded.
- **Required lives:** Begin each new game with four lives and never exceed four. Completing a task within its allotted timeframe restores one life, capped at four (lives = min(4, lives + 1)). Award a given task's life bonus only once. Display current lives clearly and preserve them across missions and camera changes.
- **Proposed:** Use completion of the entire timed mission as the initial qualifying task rather than every individual interaction, unless team specifies finer task deadlines. Timeout costs one life; no permanent lockout. In Untimed mode, no time-based life loss; proposed reward one life for mission completion to maintain access to life recovery, with exact behavior TBD. Keep life rewards independent of question score and character ability activation.

### Character selection

- **Required:** Exactly five distinct main characters are playable. All five must be available at the start, and the selected character must be visibly represented during third-person office exploration and remain the same player identity during first-person missions.
- **Required:** Limit special ability types to exactly three: Boss Distraction, Mission Assistance and Express Delivery. All five playable characters retain access to the shared mission loop, educational objectives and item-delivery time bonus. Each of the five characters can select any one of the three abilities at the start of a run. Do not assign fixed abilities or character-specific gameplay advantages. Display the selected ability and unlock condition. Do not create fourth or fifth special abilities.
- **Proposed MVP:** Reuse movement, capture and mission systems; keep abilities small and balanced rather than creating separate campaigns. Allow players to return to character selection when restarting a new game.
- **Required:** Character and ability selection are independent, yielding 15 valid combinations. Proposed: one selected ability per run, with a new game allowing reselection; mid-run changes remain out of scope unless approved. Character identities below are proposed creative designs, not final approved art.

### Original playable character designs (proposed)

All five are adult cyber investigators. Cartoon versions evoke late-1980s/early-1990s Saturday-morning animation through expressive silhouettes, ink outlines, cel-style shading and playful poses, without copying existing television characters, logos, costumes or assets. Realistic versions depict the same person with corresponding wardrobe colors and accessories in grounded proportions. Backgrounds are flavor only; no identity grants a fixed ability or changes statistics.

| Character | Personality and role | Cartoon appearance | Realistic appearance | Signature flavor (cosmetic only) |
|---|---|---|---|---|
| Dex Carter | Curious, methodical security analyst; enthusiastic about gadgets | Round glasses, swept dark hair, oversized teal utility vest, cream shirt, compact scanner | Adult analyst with rectangular/round glasses, teal field vest over cream button-down and practical dark trousers | Studies the scanner and gives a confident thumbs-up |
| Roxie Volt | Energetic, decisive incident responder; loves a challenge | Angular auburn ponytail, cobalt bomber jacket with coral accents, high-top shoes | Auburn ponytail, cobalt work jacket, coral lanyard, practical sneakers | Ready stance and quick celebratory fist pump |
| Milo Static | Inventive, eccentric hardware specialist; dry humor | Tousled curls, amber work shirt, navy overalls, chunky tool pouch | Curly-haired technician in amber overshirt, navy work trousers and tool belt | Adjusts a gadget with a puzzled grin |
| Tasha Trace | Observant, calm digital investigator; detail-oriented | Dark braided hair, plum jacket, mint notebook, clean angular silhouette | Braided hair, plum blazer over a neutral top, mint notebook and dark shoes | Examines a clue and makes a note |
| Jett Byte | Relaxed, resourceful network technician; quietly competitive | Short wavy hair, green windbreaker, headphones around neck, retro sneakers | Short wavy hair, forest-green lightweight jacket, work headphones around neck, practical shoes | Checks a connection and nods |

### Character ability roster (three approved types)

All three special abilities unlock after three correct answers. The delivery time bonus is a separate universal gameplay mechanic, not an ability and not subject to this prerequisite.

| Ability (working name) | Unlock | Required effect | Open details |
|---|---|---|---|
| Boss Distraction | 3 correct answers | Redirect the distracting coworker to another office task for exactly 10 seconds while the character continues completing tasks. | Exact boss behavior, activation timing, repeat use. |
| Mission Assistance | 3 correct answers | Provide assistance to the character in completing steps during a mission. | Type of assistance, duration, activation and repeat use. |
| Express Delivery | 3 correct answers | Increase the character's walking speed when traveling to the manager's office. | Speed multiplier, duration, activation and repeat use. |

- **Proposed activation and balance:** Count three distinct correctly scored questions in the current mission (not necessarily consecutive), unlock the selected ability, and show a clear ready indicator. Proposed one use per mission with a reset at the next mission; exact trigger scope and activation rules remain adjustable. Abilities must not award unearned correct answers, bypass required educational content or break mission progression.
- **Boss Distraction proposed implementation:** Human coworkers approach and interrupt the player with contextual dialogue; the player must choose a response. The special ability redirects attention for ten seconds. Keep essential manager reporting and response delivery accessible; separate boss and manager NPCs are proposed.
- **Mission Assistance proposed implementation:** Offer contextual guidance, such as highlighting the next required interaction or providing a short clue; the player still completes required questions and interactions.
- **Express Delivery proposed implementation:** Apply a walking-speed bonus during the journey to the manager; restore normal speed upon arrival or cancellation of that journey. Ensure touch and keyboard controls work and collision rules remain valid.

### Educational implementation

- **STIX (Structured Threat Information Expression):** A standard language and format for representing cyber threat intelligence. In-game, document the captured threat using a simplified evidence card containing threat type, observed indicator and behavior or relationships. This card is a teaching abstraction, not necessarily a standards-valid STIX object.
- **TAXII (Trusted Automated Exchange of Intelligence Information):** An application-layer protocol for exchanging cyber threat intelligence. In-game, simulate sending the documented STIX intelligence through a manager/console to another defender or organization. Carrying the malware to the manager is a game metaphor, not TAXII itself.
- **Antivirus/response:** A separate defensive action. Receiving a response item after reporting and applying it to the original cubicle completes the fictional incident. STIX and TAXII do not themselves detect, remove or neutralize malware.
- **Learning feedback:** Use short, contextual explanations and active choices rather than long lectures. Clearly distinguish simulated gameplay from real-world incident response.

### v2.3 revision requirements (approved)

- Restore and preserve the earlier cartoon character identities across setup, navigation and mission UI; retain the revised Hispanic Dex and Asian Jett realistic concepts. Do not swap faces or outfits mid-run.
- Both modes use high-resolution, smooth non-pixelated 2D artwork. Cartoon: retro cel-animation-inspired outlines and rounded detailed furniture. Realistic: realistic materials, proportions, shadows, lighting and equipment throughout the environment, not only portraits. Add visible monitor, power and network cables in cubicles. Keep both modes mechanically identical.
- Expand the office: proposed 20 cubicles (including non-mission cubicles), dedicated manager/server/data rooms, wider aisles, camera following the player and meaningful travel distances. Proposed roughly 10–20 seconds for distant walks; tune for playability. No between-mission countdown; active-mission travel consumes time in timed mode.
- Capture simulated malware, approach and pick up its physical evidence case, visibly carry it to the manager, perform STIX/TAXII reporting, collect a response tool and physically return to the original workstation before remediation. Proximity gates pickup, handoff and application; no teleport or instant simulated delivery.
- The octopus boss actively patrols and pursues the player, interferes with travel and can be evaded. Boss Distraction requires placement of a decoy and lures the boss away for 10 seconds rather than making it disappear. Preserve three-correct-answer unlock and one use per mission.
- QA: verify collisions, walking routes, proximity gates, carried inventory, boss pursuit and decoy timing, unchanged seven missions/49 questions, time bonuses, scoring, both visual modes and responsive controls. Record implementation limits accurately.

### v2.4 revision requirements (approved; supersede prior octopus and portrait-avatar proposals)

- Preserve all seven missions, 49 scored cybersecurity questions, timers, lives, physical collection and return-to-source handoffs, expanded office map, shared rules and three independently selectable abilities.
- Restore the original cartoon character identity/art direction on setup and in play. Both modes show full-body character selection previews and coherent faces, bodies, skin tones, clothing and proportions in game. Retain Hispanic Dex and Asian Jett in realistic mode. Approved 2.5D rendering: original Sims-inspired natural proportions, walking, arm/leg motion, direction-facing, idle, pickup, carrying and handoff gestures; no copied proprietary models or promise of a full 3D engine.
- Animate server room cooling/ventilation fans (including rack fans where practical), with optional muted-by-default ambient audio. Both modes use consistent art styling.
- Change the question scene after every answer/continue transition: 49 distinct contextual scenario variations across seven missions, with changing backgrounds, lighting, props and event cues tied to educational content. Preserve physical position, stage, inventory, score, timer and lives; no teleporting. Use smooth transitions, avoid flashing and retain clue readability in either mode.
- Helpful manager is a separate human NPC with a visible face and body, responsive facial expressions/gestures, varied mission dialogue and an interactive handoff flow. Player must reach the office to hand off evidence, document STIX, simulate TAXII exchange, receive response and physically carry it back to the original workstation. No real data exchange.
- Replace the octopus distraction with rotating realistic workplace interruptions: chatty coworker, supervisor request, printer help, curious coworker, meeting request, forgotten password and office gossip. Exactly one interruption at a time; cycle all seven, with varied dialogue and choices. The player must select a response before the interruption is dismissed; professional deferrals/referrals allow continued work, chat costs a proposed five seconds in timed mode, and no extra question affects the 49-point score. No countdown penalty in untimed mode. Keep interruption frequency fair and prevent stacked dialogs. Manager remains helpful, separate from distractors.
- Retain the Boss Distraction ability name and 3-correct-answer unlock; redirect the active distractor to a plausible office task/phone call for 10 seconds instead of removing an NPC. All normal interruptions require a choice; this ability creates a protected window. No forced teleportation or extra lives lost for dialogue.
- QA: test full-body selection, 2.5D movement, fan rendering/audio toggle, all 49 distinct scenario IDs and transitions, manager proximity/handoff, all seven interruption types and mandatory responses, no overlap, ability cooldown, timers, scoring, physical return, keyboard/touch and browser layout. Disclose any simplified art/animation or incomplete tests. Deliver standalone playable HTML, source archive, commit the actual release where possible, and provide a verified public launch URL only if hosting is enabled.

### v2.5 revision requirements (approved)

- Improve full-body 2.5D walking using the team's supplied front/side walk-cycle reference and https://webneel.com/human-walk-cycle-animation-gif-files-animators as inspiration. Create original animation, not copies of the reference assets.
- Preserve the five character identities, matching outfits and visual modes. Use an articulated gait with opposite arm and leg movement, bent knees/elbows, controlled foot lift, grounded stance, heel/toe roll, subtle pelvis/shoulder movement and smooth direction changes. Movement-driven phase should reduce foot sliding and remain synchronized with normal and Express Delivery speeds.
- Animate standing-to-walking-to-standing transitions; show carried evidence or response equipment with constrained arms rather than swinging occupied hands. Preserve existing physical navigation and mission state. Apply equivalent natural motion to moving human NPCs; stationary dialogue characters may use subtle idle/gesture motion.
- Retain browser-only 2.5D rather than introducing a full 3D engine; disclose procedural rig limitations and any artwork compromises. Preserve all v2.4 mechanics and verify all seven missions and 49 questions, both modes, movement, carry and interruptions, timing and mobile layout.

### v2.6 revision requirements (approved; supersede older lives/retry rules)

- Use the specific team-supplied walk-cycle reference https://webneel.com/daily/1-2d-boy-walk-cycle-animation-chinese-anime-manga-gif for fluid, connected full-body movement. Create original animations, retain original character identities and the approved 2.5D renderer in both modes; do not copy the GIF.
- Add a visible loose server-room network cable extending into a navigable aisle. Passing within its hazard radius causes a stumble and balance-recovery animation and approximately two seconds of movement interruption. Preserve carried items, health and objective; allow rerouting and a cooldown that prevents continuous retriggering. Works in both modes.
- Four hearts are shared for the entire run, never replenished automatically when starting or retrying a mission. Each incorrect scored answer deducts exactly one heart in either mode; timeout deducts one heart in Timed mode. At zero, stop the entire run immediately and require a new game starting from Mission 1 with four hearts and cleared scores/progress. Show an explanation for an incorrect answer, including the fatal one.
- Completing a mission restores one heart up to four, in either mode; reward each mission at most once per run. A less-than-perfect completed mission offers Retry Mission or Continue. Retry resets that mission's questions, evidence and timer without restoring hearts, while retaining character, style, ability, prior completed missions and highest completed score for that mission. No duplicate score or completion rewards. Perfect scores show congratulations. Preserve existing timed delivery bonus and workplace interruption rules.
- Test all seven missions/49 questions, persistent hearts, immediate game over, restart, retry with no score/reward inflation, cable collision and recovery, both modes and existing interactions. Provide updated playable HTML and source; distinguish GitHub documentation/source commits from actual public hosting.

### v2.7 revision requirements (approved; supersede earlier animation and scene proposals)

- Use the team's latest reference https://webneel.com/daily/17-2d-woman-walk-cycle-animation-gif-moana as inspiration for original, relaxed everyday walking. Eliminate high knees, marching, exaggerated kick and excessive bounce. Use low foot clearance, natural stride, subtle weight shift and opposite arm swing, smooth heel-to-toe stance, and coordinated limbs. Retain both art modes, identities, outfits, and approved 2.5D approach. Do not copy proprietary animation assets.
- Realistic setup characters must look like cohesive game characters, not magazine cutouts. Use matching full-body renderings with natural head/body proportions, consistent materials and lighting, soft shadows and subtle idle motion. Use the same body design during play, with believable neck, shoulders, torso, hips and limb proportions; retain individual faces, skin tones, hairstyles and outfit themes.
- Make each of the 49 scored questions a distinct interactive cybersecurity event, not simply a recolored repeated scene. Change scenery, props, activity or investigation context after each answered question; connect visible evidence and events to the question. Keep feedback readable, use smooth non-flashing transitions, and preserve position, physical navigation, inventory, score, hearts, timer, mission and selected loadout. No additional scored questions.
- Replace server-room stumble with a visible full trip-and-fall sequence when within range of the loose cable: foot catches, torso pitches forward, arms brace, character falls to floor, pushes up and stands. Approximately three seconds of movement lock; timed countdown continues. Retain evidence and hearts, avoid repeat triggers via cooldown and permit safe alternate routes. Cartoon may be expressive, Realistic uses grounded coordinated motion.
- Retain all prior gameplay: seven missions/49 questions, four persistent hearts, wrong-answer penalties, once-per-mission recovery, optional imperfect-score retry, full restart at zero, physical evidence delivery/return, three abilities, manager dialogue, seven rotating workplace distractions, fans and optional audio, desktop and touch controls.
- QA: verify new walk motion, realistic setup/gameplay continuity, distinct question-event progression, fall phases/recovery, and prior gameplay regression. Record limits of procedural 2.5D artwork and verification. Preserve v2.6 source in Git history; publish updated playable source and local release when tested.

### v2.7 approved revisions

- Use https://webneel.com/daily/17-2d-woman-walk-cycle-animation-gif-moana as inspiration for original relaxed walking, low foot clearance, no high knees, subtle arm swing and grounded weight transfer.
- Realistic selection and gameplay use cohesive full-body character rendering, natural proportions, integrated lighting and shadows; preserve identities and outfits.
- Every answered question transitions to a distinct contextual interactive cybersecurity event with scenery, props or activity changes; retain mission state.
- Visible server cable causes a full forward trip, floor contact and standing recovery over approximately three seconds, with no heart loss or dropped items. Timer continues, cooldown prevents repeat falls.
- Preserve all v2.6 mechanics and test before release.

## 4. Visual Design and User Experience

- **Art style:** Required visual direction: the earlier Office Exploration concept (stylized modern office cubicles, desks and computer monitors, with an elevated isometric-style third-person view and visible playable character during exploration, and a first-person eye-level view during missions). Adult-friendly, polished and readable, with player-selectable Cartoon and Realistic modes. Use 2D artwork for both views: an elevated/isometric-style office map and eye-level interactive mission scenes. First-person means viewing through the character's eyes, not simply zooming the overhead map; no full 3D rendering is required.
- **Theme and atmosphere:** Modern office and IT infrastructure investigation, with either retro animated or cinematic professional presentation, playful simulated malware and an eccentric boss.
- **Visual mode selection (required):** Cartoon Mode uses original late-80s/early-90s-inspired cel-animation aesthetics, bold outlines, expressive characters and stylized environments. Realistic Mode uses grounded proportions, detailed workplace scenes and cinematic lighting. Apply the chosen style consistently to the five characters, manager, boss, malware, office, data center, server rooms and UI accents. Both modes share identical map geometry, hitboxes, interaction points, navigation, controls, question content, scoring, time budgets, lives, ability effects and difficulty. Do not make clues easier to see in one mode. Proposed: choose at game setup and retain throughout a run; allow reselection on a new game. Use shared game state and configurable art/theme assets, not two separate game implementations. Use original or appropriately licensed artwork and avoid official show characters or branding unless rights are obtained.
- **Color palette:** Proposed charcoal, midnight blue, cyan, teal and amber; exact colors TBD.
- **Characters or objects:** Five visually distinguishable playable cyber investigators, manager (non-playable), recurring eccentric boss (human workplace concept), office desks/cubicles, monitors, interactive network graphs, data center/server racks, switches, routers, visible malware representations and antivirus/response items.
- **Background and environment:** Required: a navigable modern office based on the Office Exploration concept, with clearly separated cubicles, walkable aisles, interactive desks/monitors, visible moving malware and a manager station. Required: include the office cubicles, data center and server rooms. Expanded layout: entrance/spawn, wide connected aisles, 20 cubicles including non-mission workstations, manager office, data center and server room. Seven missions remain, including linked technical rooms; distribute destinations across the floor. Exact floor plan remains adjustable; seven missions are required.
- **Menus and interface:** Required setup UI with Cartoon/Realistic selection, five clearly identifiable character options, independent choice of one of three abilities with descriptions, Timed/Untimed selection and confirmation. Show ability unlock progress (correct answers toward three when applicable), availability, selectable Timed/Untimed mode, remaining mission time in Timed mode and four-slot lives display. Required responsive mission/question tracker and correct-answer score displays, including mission results and final score out of 49. Proposed contextual interaction prompts, capture/inventory status, original-cubicle marker and STIX/TAXII learning panels.
- **Animations:** Required readable movement for character and moving malware; proposed simple capture, transfer and remediation feedback.
- **Music and sound effects:** Optional; use original or appropriately licensed assets, with mute if audio is included.
- **Accessibility requirements:** Beginner-friendly instructions and readable UI. Proposed keyboard controls, visible focus, adequate contrast and redundant text/icons so critical states do not depend on color alone; avoid flashing effects.

## 5. Technical Requirements

- **Target platform (required):** Web browser only. Deliver a responsive 2D website game playable directly through compatible desktop, tablet and mobile browsers. No native apps, app-store releases, downloadable executables, or installable web app/PWA are in scope.
- **Programming language:** Proposed HTML, CSS and JavaScript using web standards; choose simplest reliable free/open-source approach after design approval.
- **Game engine or framework:** Required free/open-source 2D stack; proposed HTML5 Canvas and JavaScript, with a lightweight open-source 2D framework only if it reduces development effort. Final framework TBD.
- **Supported devices (required):** Mobile phones, tablets and desktop/laptop computers through compatible web browsers only, with responsive scaling, touch controls and keyboard/mouse support. Proposed landscape gameplay with usable guidance on small screens; exact orientation support TBD.
- **Single-player or multiplayer:** Proposed single-player MVP; selecting one of five playable characters does not imply multiplayer.
- **Online or offline:** Browser-based gameplay served by a static website; no live threat service or dedicated gameplay backend required. Offline/installable app support is out of scope; local browser testing is permitted.
- **Save or progress tracking:** Required in-session mission progress, answered question IDs and correct-answer totals across all seven missions and camera transitions. Proposed local-device persistence; cross-device synchronization not required.
- **Performance requirements:** Responsive movement, stable touch and desktop interactions, readable UI and reasonable performance on ordinary mobile devices and computers. Specific metrics TBD.
- **Development limitations:** Very limited timeframe; minimize prompts, avoid paid tools and unnecessary dependencies; use free/open-source development technologies; original or compatible licensed assets only. GitHub is the shared repository (a proprietary hosting service).
- **Final delivery format:** Complete browser-only mobile-friendly 2D game and open-source code in the GitHub repository under the existing MIT license, with a browser launch URL and instructions. Static hosting proposed; provider TBD. No separate native or installable packages.

## 6. Development Do's and Don'ts

### DO:

- Preserve the approved game vision and requirements.
- Use the simplest reliable technical solution.
- Prioritize functional gameplay and intuitive controls.
- Produce complete, maintainable, executable code.
- Make minor, reversible decisions independently.
- Anticipate errors and unexpected player behavior.
- Test, troubleshoot, correct, and retest functionality.
- Preserve working features when making revisions.
- Maintain consistent visuals and game mechanics.
- Disclose significant assumptions and limitations.
- Keep STIX/TAXII explanations accurate and fictional threat content safe.

### DON'T:

- Introduce unnecessary features or scope creep.
- Overengineer the game.
- Alter the core vision without approval.
- Include nonfunctional buttons or unfinished features.
- Sacrifice usability for visual complexity.
- Introduce unnecessary external dependencies.
- Ask questions that can be resolved through reasonable, low-risk assumptions.
- Repeat unsuccessful troubleshooting approaches without adjustment.
- Claim functionality has been tested when it has not.
- Declare completion before meeting the acceptance criteria.
- Treat STIX or TAXII as malware, antivirus, or physical malware transfer.
- Begin implementation before explicit authorization.

## 7. Decision-Making Authority

Make minor technical and design decisions independently when reversible and consistent with the approved vision. Request clarification only when a decision materially affects the game's purpose, scope, mechanics, cost, or functionality.

When requirements conflict, apply the following priority:

1. Mandatory requirements and restrictions.
2. Core game vision.
3. Functionality and reliability.
4. User experience.
5. Visual polish.
6. Optional enhancements.

**Additional decisions requiring team approval:** Implementation authorization, material changes to the core loop, major platform/engine or scope changes, paid services and changes to educational goals.

**Additional creative freedom granted to the AI:** Suggest mission details, original visual assets, interface layout, low-risk controls and technical approaches; clearly mark proposed decisions until accepted.

## 8. Development Workflow

Once implementation is authorized, execute without requiring separate prompts for each stage:

1. Analyze the requirements and identify conflicts.
2. Establish a concise development plan.
3. Implement the core gameplay.
4. Implement the required interface and features.
5. Test functionality using available tools.
6. Identify and correct defects.
7. Retest affected features.
8. Evaluate the game against the acceptance criteria.
9. Deliver the completed product.

Continue independently within available capabilities until requirements are satisfied or a genuine blocker requires user intervention. During requirements gathering, update this document as team input arrives; do not prematurely implement.

## 9. Quality Assurance — Definition of Done

The game is considered complete when:

- It launches without known runtime errors.
- The core gameplay loop functions correctly.
- All required controls and buttons work.
- Scoring and progression function correctly, where applicable.
- Winning, losing (if applicable), and restarting work as intended.
- Required features are fully implemented.
- The interface is readable and consistent.
- The approved game vision is preserved.
- Available tests have been performed.
- Known limitations and unverified functionality are disclosed.

**Additional game-specific acceptance criteria:**

- Timed and Untimed modes are selectable; timed budgets increase from three minutes to a final boss budget within seven to ten minutes. The eccentric boss provides recoverable distractions during missions. Valid item deliveries add the configured time for all five characters in Timed mode, including before three correct answers; no duplicate bonus or countdown in Untimed mode. Each new game starts with four lives; timely task completion grants one life without exceeding four or duplicating a reward. Untimed mode does not fail due to countdown expiry.
- Both visual modes are selectable and playable with identical rules, reachable interactions, readable clues and all seven missions. All five characters have corresponding art in both styles. All 15 character/ability combinations are selectable, and character identity does not restrict abilities. Test both modes and each ability on representative browser inputs.
- Exactly three special ability types are available, and each unlocks only after three correct answers under the finalized trigger rules. Boss Distraction lasts exactly ten seconds; Mission Assistance provides usable guidance; Express Delivery increases walking speed en route to the manager. Abilities do not change earned scores or prevent mission completion. Test each ability on desktop and mobile browsers.
- Character selection offers exactly five distinct playable main characters. Each can be selected, appears correctly in gameplay, and can complete the core mission loop. Character choice does not block required educational content. Restart/new game supports selecting a different character (proposed).
- The visible player character can navigate the office and interact with multiple cubicles in elevated isometric-style third person. Starting a mission switches to an eye-level first-person 2D interactive scene rather than an overhead zoom; completing/exiting a mission returns to third-person exploration under the proposed default flow. The manager and original infected workstation are reachable. Camera changes preserve selected character, inventory, mission state and location, and all required interactions work in their intended view.
- The playable environment includes office cubicles, a data center and server rooms, with reachable interactive nodes or workstations and equivalent retro cartoon and cinematic realistic 2D visuals. Relevant missions have interactive simulated topology graphs showing connected network devices and moving suspicious traffic; the player can inspect, identify and capture a threat and return a response to its original affected location. No external network simulator or actual traffic is required.
- Exactly seven distinct missions exist, with inspectable clues and at least one moving/bouncing malware threat. Mission question counts are exactly 4, 5, 6, 7, 8, 9 and 10, with increasing difficulty.
- Mission and cumulative correct-answer scores are accurate, bounded by the relevant totals (49 overall), survive view transitions, cannot be inflated by duplicate submissions, and reset correctly for a new game.
- The 2D game launches directly in representative mobile and desktop browsers without requiring installation, with touch and keyboard/mouse input, readable responsive layouts, and no mandatory paid dependencies. Document any device/browser combinations not tested.
- The player can identify and capture a simulated threat, deliver it to the manager and receive the appropriate response item.
- The game records the original infected cubicle even if the threat moves; applying the response elsewhere does not incorrectly complete the mission.
- STIX documentation and TAXII sharing are distinct interactive learning steps with accurate feedback.
- The response can be applied at the correct cubicle, completing the mission with visible feedback.
- Invalid or repeated actions do not break mission state; restart restores a playable state.
- Presentation is adult-friendly while interactions remain easy for beginners.
- No real malware, paid runtime dependency or unauthorized external data exchange is required.

## 10. Final Deliverables

Provide:

- A complete, playable game.
- Complete source code.
- Instructions for launching and playing.
- A concise summary of implemented features.
- Testing and verification results.
- Any known limitations or unresolved issues.

**Additional deliverables:** Maintain this master prompt and README in the repository; provide asset attribution and licensing information if needed. MIT license already established.

## 11. Final Execution Directive

Use this document as the primary source of truth for development. Minimize unnecessary communication, maximize productive autonomy, and prioritize a polished, reliable product over unnecessary complexity.

Treat blank or TBD optional fields as discretionary. Do not invent mandatory requirements. Resolve low-risk uncertainties independently and disclose meaningful assumptions.

After explicit implementation authorization, do not merely describe how to build the game. Implement it, test it using available capabilities, correct identified defects, and deliver the finished product to the fullest extent possible. Until then, remain in collaborative design mode.

### Revision history

- v1.0: Original collaborative design template.
- v1.1: Adult-friendly presentation while retaining intuitive childlike search-and-find mechanics.
- v1.2: Third-person office exploration, distinct cubicle missions, moving malware, capture/manager/antivirus/return loop, and accurate interactive STIX/TAXII integration.
- v1.3: Added exactly five selectable playable main characters and character selection before missions; individual identities and special abilities remain open.
- v1.4: Approved Office Exploration visual concept as the primary navigable gameplay environment, with elevated isometric-style office presentation; exact layout and rendering implementation remain open.
- v1.5: Added dual-perspective gameplay: third-person office exploration and first-person active missions; proposed automatic transitions and persistent mission state across views.
- v1.6: Seven escalating missions (4–10 questions, 49 total), correct-answer scoring, cross-platform mobile-friendly 2D open-source requirements; retained third-person exploration and first-person mission views using 2D artwork.
- v1.7: Web browser is the sole delivery platform; retain responsive mobile and desktop browser play, 2D graphics and all prior gameplay requirements. Exclude native and installable app packages.
- v1.8: Added character-specific abilities derived from team descriptions; recorded Boss Distraction (10 seconds), Mission Assistance, and Express Delivery (increased walking speed to manager), each unlocked after three correct answers. Two remaining abilities and assignments are open.
- v1.9: Added fourth ability (Time Extension on manager delivery), Timed/Untimed modes, increasing mission time budgets from three minutes to a seven-to-ten-minute boss level, eccentric octopus-inspired boss distractions, four starting/max lives and timely task completion life rewards.
- v2.0: Added cinematic realistic 2D office cubicles, data center and server rooms, interactive Packet Tracer-inspired fictional network topology investigations, and reinforced the capture/report/return/remediate loop. Preserved seven missions and all v1.9 mechanics.
- v2.1: Reduced special ability types to the three original abilities; moved delivery time extension to a universal timed-mode reward for all five characters, independent of correct-answer ability unlocks. Character-to-ability mapping remains open.
- v2.2: Added player-selectable Cartoon/Realistic visual modes, five proposed original retro-inspired adult character designs with matching realistic versions, and independent selection of one of three abilities for any character. Both styles share all gameplay rules.

- v2.3: Authorized revised playable build; restored character continuity, smoother non-pixelated art in both styles, expanded office and cables, physical evidence transport, active boss patrol and decoy distraction.

- v2.4: Authorized full-body 2.5D character presentation and natural movement, original cartoon continuity, animated server cooling, 49 scenario variations, interactive human manager, and seven cycling mandatory-choice workplace distractions replacing the octopus.

- v2.5: Authorized original articulated, distance-synchronized walking cycle and improved turning, stance, carry and idle transitions, inspired by the team's supplied walk-cycle reference.

- v2.6: Authorized updated walking reference, server-room cable stumble hazard, persistent four-heart run health, wrong-answer penalties, mission completion recovery and optional imperfect-score retries.

- v2.7: Authorized low-knee natural walking, cohesive realistic full-body character rendering in setup and gameplay, distinctive interactive question events, and full cable trip/fall/stand recovery.

- v2.7: Relaxed walking, cohesive realistic character bodies, distinct question events and full cable fall/recovery.

### v2.8 — Realistic home-screen selection (latest approved)

The Realistic Mode setup screen displays each of the five original intact character images directly, without a separately rendered or attached body. Retain the original image aspect ratio, identities, card selection behavior and responsive layout. This supersedes the v2.7 rigged full-body setup preview only. Cartoon Mode, gameplay character models, walking/fall animations, in-game identity display and all gameplay rules remain unchanged. Chromium checks passed original image loading, all five selections, starting both modes, retained in-game rig, mobile layout and no JavaScript exceptions.

### v2.11 — Approved full-body realistic investigators and visibility fix

Use the approved integrated original full-body realistic artwork in gameplay for all five investigators, not a cropped profile photo attached to a separately drawn body. Keep original main-screen portraits intact. Use lightweight 2.5D textured animation with the head, neck, and torso kept together and lower-body movement, fall and recovery; no claim of fully rigged 3D. Ensure each selected character's texture is defined in the office SVG and referenced by its renderer. Preserve Cartoon Mode and existing mission mechanics. Focused Chromium checks verified all five texture references, nonzero rendered dimensions, walking and falling poses, and Cartoon Mode launch without JavaScript errors. Full mission regression was not rerun.

### v2.12 — Shared realistic and cartoon walking cycle

Retain approved integrated full-body realistic artwork and original selection-screen images. Drive the realistic textured mesh using the same distance-synchronized Walk25 gait pose as Cartoon Mode, including coordinated arm/leg motion, alternating strides, low foot clearance, foot roll and body sway. The texture mesh adapts motion to the original poses; it is not an exact 3D skeletal animation. Preserve existing fall and recovery, reduced-motion support, and all mission rules. Focused Chromium tests verified standing, walking and falling poses for all five realistic investigators, cartoon walking and no JavaScript exceptions; full mission regression and live hosting were not verified.
