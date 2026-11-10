# Project Browser and Inspector

The two panels that float over the map: the **project browser** on the left says what the map holds, the **inspector** on the right shows and changes what you selected. Both are split into tabs and folds, so you see one thing at a time instead of scrolling.

![The project browser with its tabs, and the inspector with a selected object](images/project-tiles.png)

**On this page:** [The project browser](#the-project-browser) · [The inspector](#the-inspector) · [Folding the panels away](#folding-the-panels-away)

---

## The project browser

At the top it always shows the **name of the map**, how many tiles, objects, splines and connections it has, and warnings, such as tiles that are missing. Below that, tabs show one thing at a time. A tab that has nothing to show is left out, and the tab you chose stays when the panel is drawn again.

| Tab | What it shows |
|---|---|
| **Tiles** | The list of tiles with their number of objects and splines. A tile marked *edited* has changes in your project. Click a tile to select it. The field **Find a tile** filters the list by coordinates such as `2,-1` or by part of a file name. |
| **Map** | The map's description, and the **Map settings...** button; see [Map Tiles and New Maps](Map-Tiles-and-New-Maps#changing-the-settings-of-a-map). |
| **Entries** | The entry points of the map, and a place to make new ones; see [Entry Points](Entry-Points). |
| **Chrono** | The chrono variants and the date you look at; see [Chrono Variants](Chrono-Variants). |
| **Lines** | The bus lines of the map with their stops and trips. Click a line to highlight it on the map; see [Viewing a Map](Viewing-a-Map). |
| **Paths** | The AI paths of roads, footpaths and rail, and how many of each have an open end; see [AI Traffic](AI-Traffic#paths). |

The **Routes** and **Paths** buttons of the view bar open their tab by themselves.

![The Entries tab](images/project-entries.png)

---

## The inspector

The header is one line: the **name of the tile** and how much it holds (*Objects 240 · Splines 4 · Connections 5*). With nothing selected, the inspector shows the tile. With something selected it has two tabs: **Selection** and **Tile**.

![The Selection tab: a selected object](images/inspector-selection.png)

### Selection

The selected object, spline or group, with its values in compact rows: **X**, **Y** and **Height** in one line, **Heading**, **Pitch** and **Bank** in the next. Settings that belong together sit in **groups that fold**. Click a group's title to open or close it; MapWorks remembers which are open.

| Group | What is in it |
|---|---|
| **Type and labels** | *Change type...* and the text lines of an object; see [Objects](Objects#attached-objects). |
| **Variable parent** | The element an object takes its data from, such as the crossing of a traffic light; see [Objects](Objects#variable-parent). |
| **Heights** | The heights of both ends of a spline. |
| **Cant and skew** | The banking and skew of a spline; see [Roads](Roads#changing-roads). |
| **Texture and mirroring** | *Mirrored* and *Tex. offset* of a spline; see [Roads](Roads#changing-roads). |
| **Traffic rules** | Speed, amount of traffic, who may use the lanes, no overtaking; see [AI Traffic](AI-Traffic#traffic-rules). |
| **AI paths** | The paths of the selected piece. |

**Apply**, **Level ground** and **Delete** stay in a bar at the bottom of the panel, so you do not have to scroll to them. A value you changed counts only after you press *Apply*.

### Tile

![The Tile tab](images/inspector-tile.png)

- The tile's **file**, and the lowest and highest height of its **terrain**.
- **Export terrain as .x...**: see [Terrain](Terrain#exporting-the-terrain-of-a-tile).
- **Water**: *Add water* at the height you type, change the height later, or remove the water; see [Terrain](Terrain#water). **Delete tile** removes the tile; see [Map Tiles and New Maps](Map-Tiles-and-New-Maps#deleting-a-tile).
- The picture on the ground of the tile; see [Satellite and Terrain](Satellite-and-Terrain).
- **Find by ID or name** finds an object or spline of this tile by its ID or by part of its file name. It helps with things hidden under others, or named in a message of the map check. Click a hit to select it. At most ten hits are shown; narrow the search to see the rest.

---

## Folding the panels away

The arrow at the top of each panel folds it away, so the map has the whole window. **View > Project browser** and **View > Inspector** bring them back. See [The Window](The-Window).

---

[Back to Features and Functions](Features-and-Functions)
