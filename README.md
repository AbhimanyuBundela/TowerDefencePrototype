# Tower Defence Prototype

A Unity tower-defence prototype built with C#.

## Project details

- **Engine:** Unity 2020.2.0f1
- **Language:** C#
- **Core systems observed:** enemy spawning, wave progression, win-condition enemy tracking and tower/building selection.
- **Project dependencies:** see `Packages/manifest.json`.

## Open the project

1. Install Unity **2020.2.0f1** using Unity Hub.
2. Clone or download this repository.
3. Add the repository folder in Unity Hub and open it with the specified Editor version.
4. Wait for package resolution and asset import.
5. Open the intended gameplay scene from the Project window and press **Play**.

## Core scripts

- `EnemySpawner` — coordinates enemy spawning and wave progression.
- `BuildingManager` — maintains the currently selected building/tower prefab.

The current codebase is a prototype. Scene references, prefabs, wave configuration and UI hookups should be inspected in the Editor before extending or building the project.

## Repository layout

- `Assets/` — scenes, scripts, prefabs and art.
- `Packages/manifest.json` — package dependencies.
- `ProjectSettings/` — Unity project settings.

## Development

Keep asset `.meta` files and project settings under version control. Unity-generated caches, logs, build output and local IDE files are excluded by `.gitignore`.

Controls, supported platforms, balancing rules and build steps should be documented after a verified playthrough.
