# Map Tiles and New Maps

An OMSI map is made of square **tiles**. This page covers how to start a new map, how to add tiles to a map and take them away again.

![The New map dialog](images/newmap-dialog.png)

**On this page:** [A new map](#a-new-map) · [Changing the settings of a map](#changing-the-settings-of-a-map) · [Adding a tile](#adding-a-tile) · [Deleting a tile](#deleting-a-tile) · [Tile size](#tile-size)

---

## A new map

Choose **File > New map...** or the **New map** card of the start screen. MapWorks makes a map folder in the `maps` folder of your OMSI installation, **based on a map of your installation as a template**. AI lists, drivers, parked cars, holidays and every setting you do not change come from the template. The template itself is not changed.

The dialog has these parts:

| Part | What you set |
|---|---|
| **Map** | The **template** (*Choose...* picks another map of your installation; the new map goes next to it), the **name in OMSI** (what the map list shows), the **folder** (follows the name until you change it) and a **description** for the game's map list. |
| **Land** | The **size in tiles** (1×1, 2×2, 3×3, 4×4, 5×5, 7×7 or 9×9) and the **ground height** (m) of all terrain. Roads and objects built later follow it. |
| **Traffic** | Whether traffic keeps **right** or **left**; how busy the streets are (**Cars**) and how many passengers wait at stops (**Passengers**), as factors on the template's daily curve; and **Real rail**, where trams and trains follow the switches of their tracks. |
| **Era and fares** | The first and last **years** a timetable may be set in, the **year offset** (added to today's year when the game starts at the real date; Berlin-Spandau has -25 for the 1980s), the **money** system and the **ticket** pack. |
| **Seasons** | *As template*, *Snowy winter*, *Mild winter* or *Summer only*, or your own list: add, remove and change each season (its kind and its first and last day). A new season starts the day after the last one; overlapping seasons are reported. |
| **Ground texture (all tiles)** | Pick one of the ground textures of your installation, shown as small pictures, for all tiles. Without a choice the template's ground stays. |

Press **Create**. The map opens ready to edit, and a project is made for it under `Documents\OMSI MapWorks\Projects`. Maps you make with MapWorks are yours: they export back into their own folder ([Saving and Exporting](Saving-and-Exporting)).

---

## Changing the settings of a map

Open the **Map** tab of the project browser and press **Map settings...**. The dialog is the one of a new map, filled with the values the map has **now**: name and description in OMSI, the side traffic keeps to, how busy cars and passengers are, rail, years, money, tickets, seasons and the ground texture. Change what you want and press **Apply**; everything you leave alone stays as it is.

- The changes go into the **project copy** of the map's `global.cfg` and into its export; the original map is not changed. You need a project ([Getting Started](Getting-Started)).
- **Cars** and **Passengers** multiply the map's daily curve by the factor. 1.00× leaves it as it is; apply it again and it multiplies again.
- **Seasons** *As now* keeps the seasons; **Ground texture** keeps the map's ground until you pick one for all tiles.
- Changing the side traffic keeps to writes **only the switch**. Roads and AI paths that exist stay as they are.
- The map settings have **no undo step**.

---

## Adding a tile

Open a map you can edit and point near the map's **edge**: a **plus** appears beside the edge under the pointer. Click it, and a new tile is added there.


If **New tiles get pictures by themselves** is ticked in the [Satellite and Terrain](Satellite-and-Terrain#pictures-tab) window, it gets its aerial picture, and its heights too if you ticked *Also load terrain heights*.

---

## Deleting a tile

Select the tile and press **Delete tile** in the tile's inspector; **click twice to confirm**. The road chain offsets and the rows of the neighbours are kept right.

---

## Tile size

Classic maps use tiles of **300 m**. Maps with OMSI world coordinates, such as Berlin-Spandau, use tiles of the Web Mercator grid, which are about **372 m** wide at that latitude; MapWorks reads the tile numbers and draws them right. A new map is always a classic map with 300 m tiles.

---

[Back to Features and Functions](Features-and-Functions)
