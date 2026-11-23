# Getting Started

This page takes you from starting MapWorks to a map you can edit and drive: the three ways in, the difference between maps made with MapWorks and other maps, what a project is, and how to export.

![The start screen: Open project, Open OMSI map and New map](images/gs-start-screen.png)

**On this page:** [The start screen](#the-start-screen) · [Two kinds of maps](#two-kinds-of-maps) · [Projects](#projects) · [A first session](#a-first-session) · [The File menu](#the-file-menu)

---

## The start screen

When MapWorks starts without a map, it offers three cards. Below them it lists the maps and projects you opened last.

| Card | What it does |
|---|---|
| **Open project** | Continues a MapWorks project (`.omproj`). |
| **Open OMSI map** | Opens the `global.cfg` of a map in your OMSI installation to look at it. |
| **New map** | Starts an empty map with its first tile, based on a map of your installation as a template. See [Map Tiles and New Maps](Map-Tiles-and-New-Maps). |

---

## Two kinds of maps

MapWorks treats two kinds of maps differently, so that **a map of your installation is never changed by accident**.

| | Maps made with MapWorks | Other maps (base game, add-ons, maps of others) |
|---|---|---|
| **Editing** | Open ready to edit, right after *New map* or *Open OMSI map*. | Open to look at; **File > Save map project as...** makes them editable. |
| **Project** | Made for you under `Documents\OMSI MapWorks\Projects`, or the project you used for the map before. | Saved where you choose. |
| **Export** | Back into the map's own folder, under its own name. | Into a separate folder next to the original, such as `<Map> (MapWorks)`. |

MapWorks knows its own maps by the file `mapworks-map.txt` it puts in every new map folder. Maps made with earlier versions are known by the line "Created with OMSI MapWorks" in their `signalroutes.cfg`.

---

## Projects

A **project** is a small `.omproj` file that points to the map, with a folder `<Name>.workspace` beside it. All your changes go into the workspace until you export; the original map is never written. See [Saving and Exporting](Saving-and-Exporting) for how it all fits together.

Saving is safe: every file is written to a temporary file first, so an interrupted save never leaves a half-written file.

---

## A first session

1. **Open an OMSI map** (card *Open OMSI map*) and choose its `global.cfg`, for example in `maps\Grundorf`. The map opens from above; zoom with the mouse wheel and move the view by dragging with the right or the middle mouse button. See [Viewing a Map](Viewing-a-Map).
2. Look around: switch *3D*, *Routes* and *Paths* in the bottom bar, or run **View > Check map...** ([Checking a Map](Checking-a-Map)).
3. To change anything, press **File > Save map project as...** and choose where the project goes. The status line shows the project in its right corner.
4. Edit: pick a tool from the toolbar at the bottom, for example the road tool ([Roads](Roads)) or the object tools ([Objects](Objects)). Ctrl+Z undoes every change.
5. Press **File > Export to OMSI...**. MapWorks suggests the folder; the exported map is what you drive in openOMSI or OMSI 2.

---

## The File menu

- **New map...** starts a new map from a template.
- **Open MapWorks project...** continues a project.
- **Save map project as...** makes a map of your installation editable.
- **Export to OMSI...** writes the map with your changes.
- **Open OMSI map...** opens a map of your installation to look at.

---

[Back to Features and Functions](Features-and-Functions)
