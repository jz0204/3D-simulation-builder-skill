# Texas A&M in College Station

Aggieland is a Three.js simulator of the Texas A&M campus. The links below let you compare a modeling brief with the public game and the files that implement it. [Play on Vercel](https://am-simulator.vercel.app/) · [Play on GitHub Pages](https://jz0204.github.io/am_simulator/) · [Game source](https://github.com/jz0204/am_simulator)

## Example brief

> Use $3d-simulation-builder with the attached place.json. Model the Eller Oceanography & Meteorology Building and its neighboring courtyard. Show the whole tower from the lawn, make the entrance recognizable at walking height, and keep the approach clear. Compare the same camera angle at low and high quality.

The brief scopes the work to one landmark in an existing campus project. Copy it and change the place, landmarks and movement modes to adapt it to another site. [place.json](place.json)

## Inspect the result

1. Open the O&M landmark and enter the campus. From the lawn, compare the tower’s silhouette with its entrance canopy and the window bands that wrap around the facade. [Open O&M](https://am-simulator.vercel.app/#om-building) · [Tower geometry](https://github.com/jz0204/am_simulator/blob/main/src/landmarks/om-tower.js)
2. Walk from the lawn toward the entrance, then around the block. Check where the paving meets the walls and how the adjacent buildings frame the courtyard. [Site details](https://github.com/jz0204/am_simulator/blob/main/src/landmarks/om-site.js) · [Neighboring buildings](https://github.com/jz0204/am_simulator/blob/main/src/landmarks/om-neighbors.js)
3. Open **Simulation**, switch between **Low** and **Ultra**, and repeat the approach. Watch the facade edges, window relief and shade while checking that the same paths remain accessible. [Rendering and measurement guide](../../skills/3d-simulation-builder/references/visual-performance.md)

The game combines mapped footprints, terrain and campus reference material with reconstructed architectural details. Source provenance and asset credits belong with the game. [Geographic and visual sources](https://github.com/jz0204/am_simulator/blob/main/public/data/sources.txt)
