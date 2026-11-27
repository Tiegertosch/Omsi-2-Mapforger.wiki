# Chrono Variants

OMSI maps can change over time: road works that start on a date and end on another, a building that is there from 1990 on. These are **chrono variants**. MapWorks shows the map as it looks on any date, and lets you make and change variants.

![The Chrono tab of the project browser, with a date and the variants of the map](images/chrono-section.jpg)

**On this page:** [Seeing a date](#seeing-a-date) · [Making a variant](#making-a-variant) · [Editing a variant](#editing-a-variant) · [What a variant cannot take yet](#what-a-variant-cannot-take-yet)

---

## Seeing a date

The **Chrono** tab of the project browser lists the map's chrono variants and their dates.

1. Type a **date** (`yyyy-mm-dd`) and press **Show**. The map is drawn as it looks then: variants that are active on that day apply.
2. **Base map** goes back to the map without any variant.

The tab says which variants are active, and that this view is read-only.

---

## Making a variant

Press **New variant...** and give it a name and a start date, and an end date if it has one. The variant applies **from that date on**, such as road works. MapWorks opens it for editing.

---

## Editing a variant

**Edit** next to a variant opens it. While you edit, the status line says *Editing the chrono variant ...*.

![Editing a variant: the Chrono tab says which variant is open for editing](images/chrono-edit.jpg)

Everything you change goes into the variant's own **change lists**, written the way OMSI's own variants do. The base map stays as it is. All changes go into the project like any others, and **Ctrl+Z** undoes them (**Ctrl+Y** redoes).

**Base map** in the project browser ends editing.

### Days

While a variant is open for editing, the Chrono tab shows its **first and last day** as fields. Change them and press **Apply days**. If the day you are looking at no longer falls inside them, the map is shown on the new first day again and the undo steps are cleared.

### Objects

You can **place, move, turn and delete objects**. Objects of the base map that a variant moves become **copies with new IDs**, as OMSI's own variants do.

### Type and labels

Select an object, or an object attached to it (the line signs at a stop, for example), and the inspector offers:

- **Change type...** opens the object library as a chooser. Click the new object: it takes the place, orientation and labels of the old one. Esc leaves the type as it is.
- **Labels** are the text lines of the object, such as the name on a stop sign or the number on a line plate. Edit the lines and press **Apply labels**; all lines are written at once and fill the object's text variables in order.

This works in a variant and in the base map. In a variant the change is written into the variant ([typ] and [relabel] in its change list); the base map keeps its own type and labels.

### Traffic rules and right of way

With **Paths** on, the **Traffic rules** of the inspector and the **Traffic rules tool** (V) work in a variant too. They write rules into the variant and switch the base map's rules off for the lanes you changed; editing the same lanes again replaces your earlier change. See [AI Traffic](AI-Traffic).

### Road types and deleting roads

Select a road piece (a *spline*) in a variant:

- **Change type...** opens the road menu as a chooser: click the road type the piece becomes. It keeps its place.
- **Delete in variant** (or **Del**) takes the piece away from the day the variant starts. The neighbouring pieces, the terrain and the chains of the base map stay as they are. MapWorks does not refuse when something still refers to the piece, but the status line names what does, and rows of objects along the piece go with it.

### New roads

With the **road tool** you can build new roads in a variant, for example a diversion around a building site. Click to start a road, or click on a **free road end** to meet it; click again for each bend; **Esc** ends the road. A road in a variant **stands alone**: no junctions, no parallel roads, no corners rounded against the road before it (set the corner radius to 0) and no fitting of the terrain. A piece next to a deleted piece counts as free, so a diversion can join where the road was cut. OMSI joins lanes that meet by position and direction.

### Lines

The **Chrono** tab lists *Lines switched off by this variant*. A ticked line is switched off from the variant's first day on; unticked, it keeps running. The status line says which lines the variant switches off.

---

An export writes all new, edited and deleted chrono variants of the map.

---

## What a variant cannot take yet

A variant takes objects, their types and labels, traffic rules and right of way, road types, new roads, deleting roads, and switched-off lines. Everything else stays with the base map: **junctions, lane connections, road types of your own, terrain, parallel roads**, and the **stops, connections and trips of the timetable**. If you try, the status line says to choose *Base map* first. See [Limitations](Limitations). The map check ([Checking a Map](Checking-a-Map)) reads existing variants and reports problems in them.

Changes to variants have been checked in MapWorks; openOMSI has so far confirmed the labels.

---

[Back to Features and Functions](Features-and-Functions)
