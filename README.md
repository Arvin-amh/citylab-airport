# CityLab Airport

A C++17 and OpenGL airport scene built by Team 17 for the AUT Computer Graphics course. The scene spans plots TR-4 and TR-5 and includes a passenger terminal, parking garage, CIP building, control tower, hangar, cargo area, and airport circulation routes.

- **University** · Amirkabir University of Technology
- **Course** · Computer Graphics, Fall 2026
- **Team** · Arvin Amirhosseini and Pourya Fahimi
- **Phase 1** · Build the Plot, due 2026-12-11 23:59 Tehran time
- **Phase 2** · Animate the Plot, due 2026-12-18 23:59 Tehran time

## What the repository contains

- `teams/team17/src/` contains the team’s scene implementation.
- `teams/team17/assets/` contains team assets used by the scene.
- `teams/team17/report/` contains presentation material and recorded progress.
- `teams/team17/INTERIOR.md` documents the terminal layouts and paths through the scene.
- `core/`, `sdk/`, `city/`, and `tools/` belong to the shared course framework.

The team’s confirmed source comes from the [Team 17 development branch](https://github.com/Arvin-amh/Computer-Graphics-Fall-2026/tree/team17). This branch documents the airport and Phase 1. Phase 2’s deadline is listed for reference.

## Build and explore

Install Python 3, CMake, a C++17 compiler, and the platform’s OpenGL and GLUT development dependencies. The [course setup guide](CITYLAB.md) lists the platform-specific installations. From the repository root, run:

```sh
python3 tools/citylab.py lint team17
python3 tools/citylab.py check team17
python3 tools/citylab.py run team17
```

Use WASD and the mouse to move and look. F9 changes the camera mode, F8 resets the view, and R switches the terminal cutaway view. See the team’s interior guide for a walkthrough.
