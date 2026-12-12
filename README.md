# PlantMorph: free 3D plants at real scale

**194 real plant species for landscape design**, modelled in 3D at their real size, with their botanical names. The Éco model of every plant is free, personal and commercial use, no account.

[Browse on plantmorph.com](https://plantmorph.com/bibliotheque?src=github) · [By type](#browse-by-type) · [Packs](species/packs.md) · [catalog.json](catalog.json) · [Français](README.fr.md)

<table><tr>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=acer_palmatum&season=autumn&src=github"><img src="thumbs/acer_palmatum.png" width="128" alt="Acer palmatum, free 3D plant"><br><sub><i>Acer palmatum</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=aronia_melanocarpa&season=spring&src=github"><img src="thumbs/aronia_melanocarpa.png" width="128" alt="Aronia melanocarpa, free 3D plant"><br><sub><i>Aronia melanocarpa</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=athyrium_filix_femina&season=spring&src=github"><img src="thumbs/athyrium_filix_femina.png" width="128" alt="Athyrium filix-femina, free 3D plant"><br><sub><i>Athyrium filix-femina</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=bouteloua_gracilis&season=summer&src=github"><img src="thumbs/bouteloua_gracilis.png" width="128" alt="Bouteloua gracilis, free 3D plant"><br><sub><i>Bouteloua gracilis</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=calamagrostis_acutiflora&season=summer&src=github"><img src="thumbs/calamagrostis_acutiflora.png" width="128" alt="Calamagrostis × acutiflora, free 3D plant"><br><sub><i>Calamagrostis × acutiflora</i></sub></a></td>
<td align="center" width="16%"><a href="https://plantmorph.com/studio?species=calamagrostis_brachytricha&season=summer&src=github"><img src="thumbs/calamagrostis_brachytricha.png" width="128" alt="Calamagrostis brachytricha, free 3D plant"><br><sub><i>Calamagrostis brachytricha</i></sub></a></td>
</tr></table>

## A plant, not a prop

Each plant is generated from its own botanical sheet: habit, leaves, flowers, fruit and seasons are written for that species, not assembled from a generic tree. On its page you can turn it around, change the season and see its size against a person.

- **Real scale**: metres, y up, origin at the collar (the base of the plant). Never rescale a plant to fit; pick another stage instead.
- **Real names**: taxon, cultivar and family. No “tree_01”.
- **Free Éco model** of every plant, at the stage and season of its sheet (when it is in flower). Other ages, seasons, habits and qualities are part of PlantMorph Pro.

## Get a plant

Open its page from the tables below and press **Download**: the Éco GLB comes with no account. Then load it as it is:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('acer_palmatum.glb'); // the file you downloaded
scene.add(gltf.scene); // already in metres, standing on y = 0: do not scale it
```

GLB opens in Blender, SketchUp, Twinmotion, Enscape, Unreal, Unity, Godot and three.js.

## Browse by type

| Type | Species |
|---|--:|
| [Trees](species/trees.md) | 28 |
| [Shrubs](species/shrubs.md) | 51 |
| [Perennials](species/perennials.md) | 89 |
| [Grasses](species/grasses.md) | 21 |
| [Groundcovers](species/groundcovers.md) | 4 |
| [Climbers](species/climbers.md) | 1 |

Plant selections by project type (town garden, four-season border, country hedge…): [packs](species/packs.md).

## Botanical status

Every entry says how far it has been checked: **Documented** (sources, photos and render comparisons), **Partly researched**, or **From model knowledge, not botanically validated** (114 of 194 today). Spotted something wrong about a species? Open an issue: it goes straight to the workshop.

Exposure, soil and hardiness are not recorded yet: check them for your site.

## For tools and agents

[`catalog.json`](catalog.json) lists every species with its real size, flowering months, status and page link. The same list is served live at https://plantmorph.com/catalog.json, with one plain HTML page per species under https://plantmorph.com/plantes/ and a guide for agents at https://plantmorph.com/llms.txt.

Missing a species? Open an issue with its botanical name; no similar plant is ever substituted.

## What is in this repository

An index: names, sizes, links and small thumbnails. **There are no 3D files here**: they stay on plantmorph.com, so a link always gets the current version of a plant. The index is generated from the live catalogue (last update 2026-12-12).

## Licence

This index may be copied, linked to and built on freely ([LICENSE.md](LICENSE.md)). The 3D models it links to are covered by [their own terms](https://plantmorph.com/conditions-beta): use them in personal and commercial projects, change them as you like, credit “3D plants: PlantMorph” where your work has credits. Do not redistribute the model files themselves, and do not use them to train AI. The PlantMorph name and logo are not licensed here.
