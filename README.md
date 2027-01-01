# MapUtils 3D Maps (`MapUtils_3D`)

**MapUtils 3D Maps** is the optional high-resolution 3D relief map texture pack for **MapUtils**.

> **Requires [MapUtils](https://www.curseforge.com/wow/addons/maputils)** (`RequiredDeps: MapUtils`). This addon only contains 3D map textures and map block definitions — it does nothing on its own without **MapUtils** installed and enabled.

## Why is this a separate addon?

High-resolution 3D map textures take several hundred megabytes of storage. Keeping them in a dedicated companion addon means:

- **MapUtils** stays lightweight for players who prefer the classic painted map or minimap terrain.
- Regular **MapUtils** code updates and bug fixes remain small, fast downloads — you only need to update **MapUtils 3D Maps** when new or improved 3D maps are released.

## Features

- **High-resolution 3D relief world map (`Smart-512`):** Full `512 px/ADT` 3D terrain across all of **Eastern Kingdoms**, **Kalimdor**, **Teldrassil**, and **Zephras Isle** — matching native WoW minimap sharpness while keeping file size compact.
- **HQ Capital Cities with roof cutaways:** Full `512 px/ADT` detail for **Stormwind**, **Ironforge**, **Darnassus**, **Undercity**, **Orgrimmar**, and **Thunder Bluff**, with low architectural roof cutaways so building interiors open up cleanly as you zoom in.
- **Toggleable & auto-fading 3D trees and city roofs:** Tree canopies and building roofs can fade out automatically when zooming in closely, stay always visible, or be hidden completely — with adjustable opacity sliders and quick toggles right in the World Map cogwheel menu.
- **Seamless deep ocean & Great Sea Maelstrom:** Replaces the parchment backdrop in 3D mode with a seamless `1024x1024` deep ocean surface and a hand-painted Great Sea Maelstrom on the Azeroth overview.
- **3-Stage Zoom Mixer integration:** Works seamlessly with MapUtils' **One Map** and **3D + Zoom Mix** style, letting you independently choose **Painted Map**, **3D Map**, or **Minimap Terrain** for Far, Mid, and Near zoom levels.
- **Viewport culling:** Only visible 3D tiles are rendered for smooth panning and zooming.

## Supported clients

- **WoW Forever** (full world: Eastern Kingdoms, Kalimdor, Teldrassil, Zephras Isle, and all 6 capital cities)

*(Additional clients/expansions may be added in future updates.)*

## Installation

1. Install and enable **[MapUtils](https://www.curseforge.com/wow/addons/maputils)** first.
2. Download **MapUtils 3D Maps** from [CurseForge](https://www.curseforge.com/wow/addons/maputils-3d) or [GitHub Releases](https://github.com/d4kir92/MapUtils_3D/releases), or copy the `MapUtils_3D` folder into your World of Warcraft `Interface/AddOns` directory.
3. Enable **MapUtils 3D Maps** in the character-selection add-on list.
4. **Fully restart World of Warcraft** so the client loads the new `.blp` texture files.

## How to enable in game

1. Open MapUtils settings via `/maputils` (or the minimap button).
2. Go to **Appearance -> Zone map style**.
3. Select **3D Map** (pure 3D relief map) or **3D + Zoom Mix** (customize Far / Mid / Near transitions between Painted Map, 3D Map, and Minimap Terrain).
4. Adjust **3D trees** and **3D city roofs** (`Auto-fade`, `Always shown`, `Hidden`, plus opacity) in Settings or via the World Map cogwheel menu.

## License

MapUtils_3D is licensed under the GNU General Public License v3, see `LICENSE`.

## Author

D4KiR
