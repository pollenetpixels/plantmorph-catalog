# PlantMorph: free 3D plants at real scale

**896 real plant species for landscape design**, modelled in 3D at their real size, with their botanical names. The Éco model of every plant is free, no account, for your personal and commercial projects.

[Browse on plantmorph.com](https://plantmorph.com/bibliotheque?src=github) · [By type](#browse-by-type) · [Packs](species/packs.md) · [catalog.json](catalog.json) · [Français](README.fr.md)

<table><tr>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=acer_palmatum&season=autumn&src=github"><img src="thumbs/acer_palmatum.png" width="128" alt="Acer palmatum, free 3D plant"><br><sub><i>Acer palmatum</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=aronia_melanocarpa&season=spring&src=github"><img src="thumbs/aronia_melanocarpa.png" width="128" alt="Aronia melanocarpa, free 3D plant"><br><sub><i>Aronia melanocarpa</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=athyrium_filix_femina&season=summer&src=github"><img src="thumbs/athyrium_filix_femina.png" width="128" alt="Athyrium filix-femina, free 3D plant"><br><sub><i>Athyrium filix-femina</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=bouteloua_gracilis&season=summer&src=github"><img src="thumbs/bouteloua_gracilis.png" width="128" alt="Bouteloua gracilis, free 3D plant"><br><sub><i>Bouteloua gracilis</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=calamagrostis_acutiflora&season=summer&src=github"><img src="thumbs/calamagrostis_acutiflora.png" width="128" alt="Calamagrostis × acutiflora, free 3D plant"><br><sub><i>Calamagrostis × acutiflora</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=calamagrostis_brachytricha&season=summer&src=github"><img src="thumbs/calamagrostis_brachytricha.png" width="128" alt="Calamagrostis brachytricha, free 3D plant"><br><sub><i>Calamagrostis brachytricha</i></sub></a></td>
</tr></table>

## A plant, not a prop

Each plant is generated from its own botanical sheet: habit, leaves, flowers, fruit and seasons are written for that species, not assembled from a generic tree. On its page you can turn it around, change the season and see its size against a person.

- **Real scale**: metres, y up, origin at the collar (the base of the plant). Never rescale a plant to fit; pick another stage instead.
- **Real names**: taxon, cultivar and family. No “tree_01”.
- **Free Éco model** of every plant, at the stage and season of its sheet (when it is in flower), for personal and commercial projects. Other ages, seasons, habits and qualities are part of PlantMorph Pro (coming soon, not on sale yet).

## Get a plant

From a terminal, no install:

```sh
npx plantmorph search --type shrubs --flowering june
npx plantmorph add acer-palmatum   # saves models/acer-palmatum-eco.glb, prints its real size and credit line
```

[plantmorph on npm](https://www.npmjs.com/package/plantmorph) · [source](https://github.com/pollenetpixels/plantmorph-cli).

From your assistant (Claude, ChatGPT, Codex, Gemini, Cursor, VS Code): the public MCP server `https://plantmorph.com/mcp`, set up in one line with [plantmorph-agents](https://github.com/pollenetpixels/plantmorph-agents).

Or straight from the URL:

Every plant’s free Éco GLB has a fixed URL, `model_url` in [`catalog.json`](catalog.json): `https://plantmorph.com/modeles/<id-with-hyphens>-eco.glb`. No account, no key, CORS open. Download it, or load it straight from the URL in your own site or app:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('https://plantmorph.com/modeles/acer-palmatum-eco.glb');
scene.add(gltf.scene); // already in metres, standing on y = 0: do not scale it
```

To show someone a garden, a bed or a planting plan, make it on [plantmorph.com](https://plantmorph.com/project-composition-lab) or with the MCP server, and share its link: it opens in 3D with its ground, light and seasons, ready to be edited. A scene built from these files in a chat has none of that.

In **SketchUp**: File › Import, pick the `.glb`. It also opens in Blender, Twinmotion, Enscape, Unreal, Unity, Godot and three.js. Fetch a plant when you use it rather than the whole catalogue at once.

## Browse by type

| Type | Species |
|---|--:|
| [Trees](species/trees.md) | 217 |
| [Shrubs](species/shrubs.md) | 201 |
| [Perennials](species/perennials.md) | 374 |
| [Grasses](species/grasses.md) | 67 |
| [Groundcovers](species/groundcovers.md) | 4 |
| [Climbers](species/climbers.md) | 33 |

Plant selections by project type (town garden, four-season border, country hedge…): [packs](species/packs.md).

## Botanical status

Every entry says how far it has been checked: **Documented** (sources, photos and render comparisons), **Partly researched**, or **From model knowledge, not botanically validated** (815 of 896 today). Spotted something wrong about a species? Open an issue: it goes straight to the workshop.

Hardiness is not recorded. Exposure and soil are given for part of the species (`habitat`): the wild habitat of the species in Europe, after Ellenberg-type indicator values (Tichý et al. 2023, CC BY 4.0), i.e. what it tolerates, not a garden requirement. Check them for your site.

## For tools and agents

[`catalog.json`](catalog.json) lists every species with its real size, flowering months, status and page link. The same list is served live at https://plantmorph.com/catalog.json, with one plain HTML page per species under https://plantmorph.com/plantes/ and a guide for agents at https://plantmorph.com/llms.txt.

Missing a species? Open an issue with its botanical name; no similar plant is ever substituted.

## What is in this repository

An index: names, sizes, links and small thumbnails. **There are no 3D files here**: they stay on plantmorph.com, so a link always gets the current version of a plant. The index is generated from the live catalogue (last update 2026-12-26).

## Licence

The models are under one licence, the **PlantMorph licence**. The **free Éco model** of each plant is yours to use and modify in any number of projects, personal or commercial, and to hand over inside a project.

- **The files themselves stay on plantmorph.com**: they may not be sold, shared or re-hosted, original or modified, alone or in a pack or library, nor collected in bulk. A tool whose users pick plants loads each file from its `model_url`, names itself in the `User-Agent` header and says the plants come from PlantMorph; a site or an app that shows a scene may host the models of that scene, without offering them for download. A site or tool mainly meant to offer 3D models for download, ours alone or among others, needs a written agreement; an extension or a garden tool that places plants in its user’s scene does not.
- **No commercial 3D model generator** may be built or trained with them. Studying the models, experimenting and research stay allowed.
- **Credit**: please credit PlantMorph when you publish. Every entry of `catalog.json` carries its ready-made `credit` line, for example: *Acer palmatum by PlantMorph (https://plantmorph.com/plantes/acer-palmatum)*.

The same licence covers the Pro qualities, the generation parameters, renders and texts. Full terms, with the case of files obtained from 13 to 26 December 2026: https://plantmorph.com/conditions-beta.

This index may be read, quoted, indexed and linked to freely, and used by a tool or an assistant to find plants; it may not be copied to build another plant library ([LICENSE.md](LICENSE.md)). The PlantMorph name and logo are not licensed here.
