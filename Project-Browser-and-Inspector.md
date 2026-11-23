# Project Browser and Inspector

The lists of the map are in the bottom bar, and the **inspector** shows and changes what you selected. Lists open as popups above the bar; the inspector floats next to the selected element. Both are split into tabs and folds, so you see one thing at a time instead of scrolling.

![The Tiles popup of the bottom bar, with the tiles of the map](images/project-tiles.jpg)

**On this page:** [The lists](#the-lists) · [The inspector](#the-inspector) · [Showing and hiding](#showing-and-hiding)

---

## The lists

Each button of the bottom bar opens its list as a popup above the bar. The popup of the tiles has tabs at its top, and the others open one list each:

| List | What it shows |
|---|---|
| **Tiles** | The tiles of the map with their number of objects and splines. A tile marked *edited* has changes in your project. Click a tile to select it. The field **Find a tile** filters the list by coordinates such as `2,-1` or by part of a file name. |
| **Objects** | Every placed object, grouped by type, tile or as a flat list, with a search. See [Objects](Objects#the-objects-list). |
| **Paths** | The AI paths of roads, footpaths and rail, and how many of each have an open end. See [AI Traffic](AI-Traffic#paths). |
| **Lines** | The bus and rail lines with their stops and trips. Click a line to highlight it on the map. The timetable and the vehicle groups open from here; see [Timetables](Timetables). |
| **Chrono** | The chrono variants and the date you look at; see [Chrono Variants](Chrono-Variants). |
| **Map** | Name, size, the settings of the map (*Map settings...*), the parking list and the traffic curves; see [Map Tiles and New Maps](Map-Tiles-and-New-Maps#changing-the-settings-of-a-map). |

The **Routes** and **Paths** buttons of the view bar show their data on the map at the same time. A popup closes with its cross, with **Esc**, or by clicking its button again.

![The Objects popup, grouped by type](images/objects-list.jpg)

---

## The inspector

With nothing selected, the inspector shows the tile. With something selected it shows that element, and it has two tabs: **Selection** and **Tile**. At the top it always names the element or the tile.

The inspector is compact and stands at the selected element, in the view from above and in 3D. It follows the element when you move, zoom or turn the view. **Settings > Keep the inspector at the right edge** puts it back at the right edge of the window.

### Selection

The selected object, spline or group, with its values: **X**, **Y** and **Height** in one line, **Heading**, **Pitch** and **Bank** in the next. Settings that belong together sit in **groups that fold**. Click a group's title to open or close it; MapWorks remembers which are open.

| Group | What is in it |
|---|---|
| **Type and labels** | *Change type...* and the text lines of an object; see [Objects](Objects#attached-objects). |
| **Variable parent** | The element an object takes its data from, such as the crossing of a traffic light; see [Objects](Objects#variable-parent). |
| **Heights** | The heights of both ends of a spline. |
| **Cant and skew** | The banking and skew of a spline, with *Apply cant and skew*; see [Roads](Roads#changing-roads). |
| **Texture and mirroring** | *Mirrored* and the texture offset of a spline; see [Roads](Roads#changing-roads). |
| **Traffic rules** | Speed, amount of traffic, who may use the lanes, no overtaking; see [AI Traffic](AI-Traffic#traffic-rules). |
| **AI paths** | The paths of the selected piece. |

**Apply**, **Level ground** and **Delete** stay in a bar at the bottom of the panel. A value you changed counts only after you press *Apply*.

### Tile

- The tile's **file**, and the lowest and highest height of its **terrain**.
- **Export terrain as .x...**: see [Terrain](Terrain#exporting-the-terrain-of-a-tile).
- **Water**: *Add water* at the height you type, change the height later, or remove the water; see [Terrain](Terrain#water). **Delete tile** removes the tile; see [Map Tiles and New Maps](Map-Tiles-and-New-Maps#deleting-a-tile).
- **Tile properties...** and **Revert tile edits** in the right-click menu of a tile; see [Map Tiles and New Maps](Map-Tiles-and-New-Maps).
- The picture on the ground of the tile; see [Satellite and Terrain](Satellite-and-Terrain).
- **Find by ID or name** finds an object or spline of this tile by its ID or by part of its file name. Click a hit to select it.

---

## Showing and hiding

- The **close** cross of the inspector hides it. Select something again, or use **Inspector** in the View menu, to bring it back.
- The **Inspector** can also be opened at the right edge of the window instead of at the element; see the setting above.
- A popup of the bottom bar is closed by its cross or by clicking its button again.

---

[Back to Features and Functions](Features-and-Functions)
