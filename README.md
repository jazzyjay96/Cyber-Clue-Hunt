# Cyber Clue Hunt

Cyber Clue Hunt is an adult-friendly, third-person educational cybersecurity game that combines the intuitive simplicity of search-and-find puzzles with interactive office-based incident response. It is currently in collaborative design.

## Game concept

Choose one of five playable main characters, then play as a cyber investigator exploring a modern office full of interactive cubicles, using the Office Exploration concept: an elevated isometric-style third-person view with walkable aisles, visible characters, workstations and a manager station. Each cubicle presents a different mission, with clues such as graphs, monitors and simulated malware that may bounce or move between workstations.

The core mission loop is:

1. Select one of five main characters, explore the office and investigate a cubicle.
2. Identify suspicious activity and capture the simulated malware.
3. Deliver the captured threat to the manager.
4. Document the threat using a simplified STIX intelligence card and simulate sharing that intelligence via TAXII.
5. Receive an antivirus or appropriate response item.
6. Return to the original affected cubicle and apply the response to resolve the incident.

**STIX (Structured Threat Information Expression)** is a standardized language and format for representing cyber threat intelligence. **TAXII (Trusted Automated Exchange of Intelligence Information)** is an application-layer protocol for exchanging that intelligence. They are not malware types or antivirus tools. All threats and responses in this game are fictional simulations.

## Project goals

- Make cybersecurity approachable for adults, students and beginners without childish presentation.
- Teach through movement, discovery, capture and meaningful interaction rather than passive lectures.
- Deliver a small, reliable, playable experience within a limited development timeframe.
- Favor free and open-source development technologies, original or appropriately licensed assets, and minimal dependencies.
- Keep the project easy to maintain and collaborate on.

## Design documentation

Read the [Master Game Development Prompt (v1.4)](docs/MASTER_PROMPT.md) for the complete eleven-section design template, confirmed requirements, proposed decisions, scope priorities and acceptance criteria.

## Development status

**Requirements gathering — no playable build has been published yet.**

A lightweight browser-based implementation is proposed. The Office Exploration visual direction is approved. Exact camera projection, 2.5D versus 3D rendering, engine, mission count, controls, scoring, individual character identities and abilities, and other implementation details remain open. Development will begin after explicit team authorization.

## Getting started

This repository is currently a project foundation. Launch, gameplay, testing and deployment instructions will be added when a playable build is available.

## Collaboration

Use GitHub issues and pull requests to propose changes and track work. Keep suggestions aligned with the master prompt and use fictional or sanitized educational examples rather than sensitive data or real malware.

## License

Project code and original materials are licensed under the [MIT License](LICENSE). Third-party assets or dependencies remain subject to their respective licenses.
