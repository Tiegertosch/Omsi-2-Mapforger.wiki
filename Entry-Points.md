# Entry Points

An **entry point** is a place where a bus starts when you begin to drive on the map. MapWorks lists the entry points of a map, makes new ones, renames them and deletes them.

![The Entries tab of the project browser](images/project-entries.png)

**On this page:** [Seeing the entry points](#seeing-the-entry-points) · [Making an entry point](#making-an-entry-point) · [Renaming and deleting](#renaming-and-deleting) · [Good to know](#good-to-know)

You need a **project** to change entry points ([Getting Started](Getting-Started)). Every change can be undone with Ctrl+Z.

---

## Seeing the entry points

Open the **Entries** tab of the project browser ([Project Browser and Inspector](Project-Browser-and-Inspector)). It lists every entry point with its name and its tile. Click one to **select the object it stands on** in the map.

An entry point is an object of its own (`entrypoint_bus.sco`). In the map it is drawn as the **see-through box of a bus**, as OMSI's own editor draws it. It is only there for the editor; the game does not show it. Entry points may share a name: a depot, for example, has one for every place where a bus can stand.

---

## Making an entry point

1. Type a **name** in the *Name* field of the Entries tab. It must not start with a bracket.
2. Press **Place entry point** and **click in the map**. **Shift+click** makes several, **R** turns it, **Esc** stops.

The entry point is made in the tile you click. It is an object like any other: you can move and turn it with the tools Q, W and E ([Objects](Objects)). The bus starts standing on it.

---

## Renaming and deleting

Select the object of an entry point. The inspector shows the heading **Entry point** with a *Name* field and two buttons:

- **Rename** changes the name. It is kept in `global.cfg` and as the first label of the object, as OMSI does.
- **Delete entry point** deletes the entry point together with its object, as one undo step. MapWorks refuses if something else still refers to it, and says what.

**Revert tile edits** also takes away an entry point that you made in that tile.

---

## Good to know

- A map keeps **at least one entry point**.
- Entry points cannot be changed while a [chrono variant](Chrono-Variants) is open for editing, nor without a project. The panel says so.
- An entry point whose object is missing from its tile is marked in the list; the [map check](Checking-a-Map) reports it.
- Entry points follow what openOMSI's source code says. They have been checked in MapWorks, not yet in openOMSI; see [Limitations](Limitations).

---

[Back to Features and Functions](Features-and-Functions)
