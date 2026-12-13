# CityLab Airport

A C++17 and OpenGL airport scene built by Team 17 as a navigable graphics scene. The scene spans plots TR-4 and TR-5 and includes a passenger terminal, parking garage, CIP building, control tower, hangar, cargo area, and airport circulation routes.

- **Team** · Arvin Amirhosseini and Pourya Fahimi

## What it does

- Builds a three-floor terminal with check-in, arrivals, passport control, boarding gates, retail and food areas, plus a separate CIP building.
- Models runway and taxiway geometry, a passenger forecourt, garage ramps, taxi access, a control tower, a hangar, and airside cargo services.
- Shares collision and rendering geometry for walls, stairs and walkable floors. Explore the scene in walking, flight, or orbit mode, or switch the terminal to a cutaway view.
- Implements the airport using local coordinate systems, geometric transformations, and reusable OpenGL geometry.

## What the repository contains

- `teams/team17/src/` contains the team’s scene implementation.
- `teams/team17/assets/` contains team assets used by the scene.
- `teams/team17/report/` contains presentation material and recorded progress.
- `teams/team17/INTERIOR.md` documents the terminal layouts and paths through the scene.
- `core/`, `sdk/`, `city/`, and `tools/` belong to the shared CityLab framework.

See the [Team 17 development branch](https://github.com/Arvin-amh/Computer-Graphics-Fall-2026/tree/team17). The branch records the team’s development of the navigable airport scene.

## Build and explore

Install Python 3, CMake, a C++17 compiler, and the platform’s OpenGL and GLUT development dependencies. The [CityLab setup guide](CITYLAB.md) lists the platform-specific installations. From the repository root, run:

```sh
python3 tools/citylab.py lint team17
python3 tools/citylab.py check team17
python3 tools/citylab.py run team17
```

Use WASD and the mouse to move and look. F9 changes the camera mode, F8 resets the view, and R switches the terminal cutaway view. See the team’s interior guide for a walkthrough.
