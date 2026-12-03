# 3D Simulation Builder

Turn a real campus, neighborhood, or town into a walkable browser world. This Agent Skill gives a coding assistant a workflow for finding geographic data, building outdoor spaces, modeling landmarks, and measuring how the scene runs on phones and desktops. You can start with an empty game project or apply one part of the workflow to an existing scene.

**See a finished example:** explore Texas A&M’s Academic Plaza, ride a scooter to class, or fly to the O&M weather radar. [Play Aggieland](https://am-simulator.vercel.app/) · [TAMU walkthrough and example brief](examples/tamu/README.md)

## Install

From the directory of the game you want to build, run these commands for a project-local Codex installation:

```sh
git clone https://github.com/jz0204/3D-simulation-builder.git ../3D-simulation-builder
mkdir -p .agents/skills
cp -R ../3D-simulation-builder/skills/3d-simulation-builder .agents/skills/
```

Open the game project in a new Codex session and mention `$3d-simulation-builder` in your request. For a personal installation, copy the same folder into `~/.agents/skills/`. Claude Code and clients that import ZIP files can use the same package. [Client-specific instructions in English and Chinese](skills/3d-simulation-builder/README.md)

## Try it

> Use $3d-simulation-builder to build a walkable scene around Academic Plaza at Texas A&M in College Station, Texas. Include the Academic Building and Century Tree. Start me on the plaza, let me walk to the building entrance, and give me a local preview I can try on a phone.

For another place, supply its name and locality or a boundary polygon. If you already have a game, point the assistant to its working directory and describe the change. [Editable place brief](skills/3d-simulation-builder/assets/place.example.json)

## How the workflow fits together

| Stage | What to do |
| --- | --- |
| [Collect the map](skills/3d-simulation-builder/references/outdoor-data.md) | Choose sources with coverage and reuse rights for the site. Project terrain, footprints and paths into the same local meters. |
| [Walk the block](skills/3d-simulation-builder/references/walkability.md) | Use the player controller to test entrances, courtyards, slopes and bridges before detailing the scene. |
| [Model the place](skills/3d-simulation-builder/references/scene.md) | Build ordinary streets from shared pieces. Give recognizable landmarks their own silhouettes and street-level details. |
| [Measure the frame time](skills/3d-simulation-builder/references/visual-performance.md) | Compare the same walk at different quality levels. Use the included Python tool to summarize a CSV of rendered frame timestamps. |
| [Deliver a playable build](skills/3d-simulation-builder/references/delivery.md) | Open the real entry point, test a route on the target device, and include the play link and data credits. |

[Full skill instructions](skills/3d-simulation-builder/SKILL.md)

## Credit

This skill was inspired by Matthew Yu’s work on Stanford Simulator. [Matthew Yu on X](https://x.com/matthewyuart) · [Stanford Simulator](https://stanfordsimulator.com/)

The TAMU example uses its own campus data and assets. [Aggieland source credits](https://github.com/jz0204/am_simulator/blob/main/public/data/sources.txt)
