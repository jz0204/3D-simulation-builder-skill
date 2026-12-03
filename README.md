# 3D Simulation Builder Skill

**An Agent Skill for building walkable 3D browser worlds from real places.**

Give your coding assistant a campus, neighborhood, town, or boundary. The skill guides it through finding geographic data, building walkable outdoor spaces, modeling landmarks, and tuning the scene for phones and desktops. Use it to start a new project or improve an existing scene.

**Example · Aggieland Campus Simulator.** Explore Texas A&M’s Academic Plaza, ride a scooter to class, or fly to the O&M weather radar. [Play Aggieland](https://jz0204.github.io/am_simulator/) · [TAMU walkthrough and example brief](examples/tamu/README.md)

## Install in Codex

Run these commands from the project directory where you want to build the world.

```sh
git clone https://github.com/jz0204/3D-simulation-builder-skill.git ../3D-simulation-builder-skill
mkdir -p .agents/skills
cp -R ../3D-simulation-builder-skill/skills/3d-simulation-builder .agents/skills/
```

Open the project in a new Codex session and start your request with `$3d-simulation-builder`. For a personal installation, copy the same folder into `~/.agents/skills/`. Claude Code and clients that import ZIP files can use the same package. [Client-specific instructions in English and Chinese](skills/3d-simulation-builder/README.md)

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
