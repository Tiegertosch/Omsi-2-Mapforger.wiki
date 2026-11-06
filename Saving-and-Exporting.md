# Saving and Exporting

MapWorks keeps your changes in a **project** and writes a map for OMSI only when you export. This page shows how the pieces fit together, what happens to maps of your installation and to maps you made with MapWorks, and where made objects and road types go.

![How your changes travel: original map, project, exported map](images/save-export-flow.png)

**On this page:** [The project](#the-project) · [Lossless](#lossless) · [Export of a map made with MapWorks](#export-of-a-map-made-with-mapworks) · [Export of any other map](#export-of-any-other-map) · [Made objects and road types](#made-objects-and-road-types) · [Undo](#undo)

---

## The project

A project is `<Name>.omproj` plus the folder `<Name>.workspace` beside it.

- The `.omproj` file is small: it points to the map.
- The `.workspace` folder holds **every file that you changed**, and the files MapWorks adds: aerial pictures and settings under `Mapforge`, your own pictures, and so on.
- **Saving is safe.** Every file is written to a temporary file first and moved into place, so an interrupted save never leaves a half-written file.
- Maps made with MapWorks get their project **automatically**, under `Documents\OMSI MapWorks\Projects`. For other maps use **File > Save map project as...** and choose the place.

Nothing in a project is written into the OMSI map's own folder. Aerial pictures and their settings stay in the project and are **not exported**.

---

## Lossless

Whatever MapWorks does not understand stays in the files exactly as it was, **with its encoding, its byte order mark and its line endings**. A map that goes through MapWorks and out again differs only where you changed something. This is why you can open a map made with other tools, edit part of it, and export it without losing the rest.

---

## Export of a map made with MapWorks

**File > Export to OMSI...** suggests the map's **own folder and name**.

- The new version is built beside the folder first and then put in its place. **If that fails, the old version stays.**
- Afterwards the project's workspace is empty again, because the map now holds all your changes. Undo keeps working.

---

## Export of any other map

**File > Export to OMSI...** writes **`<Map> (MapWorks)`** next to the original map, with a marker file `mapforge-export.txt`. It replaces only an earlier MapWorks export in that place. **The original map is never written.**

Choose the exported folder in OMSI or openOMSI to drive your changes. Export again after more edits; the same folder is replaced.

---

## Made objects and road types

Junctions, road types and similar things that you make in MapWorks are objects and road profiles of their own. They live **in your OMSI installation**, in:

- `Sceneryobjects\Mapforge\<project>`
- `Splines\Mapforge\<project>`

so that OMSI and openOMSI find them. **Share them along with an exported map** when you give the map to others.

---

## Undo

**Ctrl+Z** and **Ctrl+Y** undo and redo every change, as long as MapWorks is open, including a whole road with its junctions in one step. After an export of a map made with MapWorks, undo keeps working too.

---

[Back to Features and Functions](Features-and-Functions)
