# SpaceShooter

A small Unity 6.7 (URP) game built as a public portfolio piece. It exists to show good game architecture, decent coding standards and responsible asset and memory management, in that order. Gameplay comes second, art last.

## Read first

- [docs/game-design.md](docs/game-design.md): the approved game design. It is the source of truth for what the game is, its goals and non-goals, constraints, and the checkpoint roadmap.
- [docs/architecture.md](docs/architecture.md): the approved architecture. It decides how the code is built.
- `docs/plans/`: implementation plans, one per step of a checkpoint.

## Tooling

The Unity Editor is usually open on this project, with the Pipeline package installed, so drive it through the `unity` CLI instead of hand-editing scene or asset YAML:
- Compile: `unity recompile --project-path F:\UnityProjects\SpaceShooter --format json`
- Edit-mode tests: `unity command test run --mode editor --filter-type Assembly --filter SpaceShooter.Tests.EditMode --project-path F:\UnityProjects\SpaceShooter --format json`
- Play-mode tests: same with `--mode playmode --async-tests true`, then poll `unity command test status`.
- Editor changes (scenes, assets): `unity command script eval`.

## Working rules

- The current code in `Assets/Scripts` is a stub. Don't base new architecture on it.
- Work in checkpoints. Each checkpoint ends with a working Windows build, an updated README and no half-built systems.
- Only add assets whose licence allows publishing them in a public repository, and credit them in the README.
- Avoid over-engineering: simple things should stay simple.
