# Chrono Variants

OMSI maps can change over time: road works that start on a date and end on another, a building that is there from 1990 on. These are **chrono variants**. MapWorks shows the map as it looks on any date, and lets you make and change variants.

![The Chrono section of the project browser, with a date and the variants of the map](images/chrono-section.png)

**On this page:** [Seeing a date](#seeing-a-date) · [Making a variant](#making-a-variant) · [Editing a variant](#editing-a-variant) · [What a variant can take](#what-a-variant-can-take)

---

## Seeing a date

The **Chrono** section of the project browser lists the map's chrono variants and their dates.

1. Type a **date** (`yyyy-mm-dd`) and press **Show**. The map is drawn as it looks then: variants that are active on that day apply.
2. **Base map** goes back to the map without any variant.

The section says which variants are active, and that this view is read-only.

---

## Making a variant

Press **New variant...** and give it a name and a start date, and an end date if it has one. The variant applies **from that date on**, such as road works. MapWorks opens it for editing.

---

## Editing a variant

**Edit** next to a variant opens it. While you edit, the status line says *Editing the chrono variant ...*.

![Editing a variant: the Chrono section says which variant is open for editing](images/chrono-edit.jpg)

In a variant you can **place, move, turn and delete objects**. The base map stays as it is. Objects of the base map that a variant moves become **copies with new IDs**, as OMSI's own variants do.

All changes go into the project like any others, and Ctrl+Z undoes them.

---

## What a variant can take

At present a variant takes objects only: placing, moving, turning and deleting them. **Roads, rules and timetables of a variant cannot be edited yet**; see [Limitations](Limitations). The map check ([Checking a Map](Checking-a-Map)) reads existing variants and reports problems in them.

---

[Back to Features and Functions](Features-and-Functions)
