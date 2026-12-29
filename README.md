# Cyber Clue Hunt

Cyber Clue Hunt is an adult-friendly, browser-only 2D dual-perspective educational cybersecurity game that combines the intuitive simplicity of search-and-find puzzles with interactive office-based incident response. It is currently in collaborative design.

## Game concept

Choose one of five playable main characters, then play as a cyber investigator exploring a modern office full of interactive cubicles, using the Office Exploration concept: an elevated isometric-style third-person view with walkable aisles, visible characters, workstations and a manager station. Seven cubicle missions progress from easy to increasingly challenging, with clues such as graphs, monitors and simulated malware that may bounce or move between workstations.

The core mission loop is:

1. Select one of five main characters and explore the office in third person.
2. Enter a cubicle mission and transition to an eye-level first-person 2D scene.
3. Identify suspicious activity and capture the simulated malware.
4. Deliver the captured threat to the manager.
5. Document the threat using a simplified STIX intelligence card and simulate sharing that intelligence via TAXII.
6. Receive an antivirus or appropriate response item.
7. Return to the original affected cubicle and apply the response to resolve the incident.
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

## Character abilities

The five playable characters will have ability options derived from team descriptions. Three ability concepts are confirmed so far, each unlocked after three correct answers:

- **Boss Distraction:** Temporarily remove the boss for 10 seconds while tasks continue.
- **Mission Assistance:** Receive assistance completing mission steps.
- **Express Delivery:** Gain increased walking speed when traveling to the manager's office.

Two remaining abilities, specific character assignments and exact activation rules are still being defined. All characters retain access to the same educational missions and scoring system.

## Project goals

- Make cybersecurity approachable for adults, students and beginners without childish presentation.
- Teach through movement, discovery, capture and meaningful interaction rather than passive lectures.
- Deliver a small, reliable, playable experience within a limited development timeframe.
- Favor free and open-source development technologies, original or appropriately licensed assets, and minimal dependencies.
- Keep the project easy to maintain and collaborate on.

## Design documentation

Read the [Master Game Development Prompt (v1.8)](docs/MASTER_PROMPT.md) for the complete eleven-section design template, confirmed requirements, proposed decisions, scope priorities and acceptance criteria.

## Development status

**Requirements gathering — no playable build has been published yet.**

Web browser delivery is required, with responsive 2D gameplay on mobile phones, tablets and computers using compatible browsers, touch and keyboard/mouse controls. No native apps, app-store releases or installable packages are planned. Free/open-source development technologies remain required; HTML5 is proposed. The Office Exploration visual direction is approved: isometric-style third-person exploration and eye-level first-person illustrated mission scenes. Seven missions and correct-answer tracking are required. The exact framework, controls, question content, individual character identities, ability assignments, two remaining abilities, and other implementation details remain open. Development will begin after explicit team authorization.

## Getting started

This repository is currently a project foundation. Launch, gameplay, testing and deployment instructions will be added when a playable build is available.

## Collaboration

Use GitHub issues and pull requests to propose changes and track work. Keep suggestions aligned with the master prompt and use fictional or sanitized educational examples rather than sensitive data or real malware.

## License

Project code and original materials are licensed under the [MIT License](LICENSE). Third-party assets or dependencies remain subject to their respective licenses.
