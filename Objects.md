# Objects

Houses, trees, signs, street furniture: everything you place on a map is an **object**. This page covers selecting, moving, turning, placing and deleting objects, and the object library.

![The object library with the objects used in this map](images/objects-library.jpg)

**On this page:** [The tools](#the-tools) · [Selecting](#selecting) · [Moving](#moving) · [Turning](#turning) · [The object library](#the-object-library) · [Placing](#placing) · [Attached objects](#attached-objects) · [Deleting](#deleting) · [Across tile borders](#across-tile-borders)

You need a **project** to change objects ([Getting Started](Getting-Started)). Every change can be undone with Ctrl+Z and redone with Ctrl+Y.

---

## The tools

| Tool | Key | What it does |
|---|---|---|
| **Drag** | Q | Select objects and drag them freely. |
| **Move** | W | Move the selection along axis arrows, including up and down. Hold Shift for whole metres. |
| **Rotate** | E | Turn the selection: a round handle from above, rings in 3D. Hold Shift for 15° steps. |
| **Delete** | Del | Delete the selection. MapWorks refuses while other parts of the map still refer to an object, and says which. |
| **Objects** | 3 | Opens the object library. |

---

## Selecting

- **Click** an object to select it. The inspector shows its values: position, height, heading, pitch and bank.
- **Ctrl+click** adds an object to the selection or removes it.
- **Ctrl+drag** on empty space selects every object in a box.
- Dragging one selected object **moves all of them**. Several objects **turn together round their middle**.

---

## Moving

Pick **Move** (W). Arrows appear on the selection: drag one to move along that axis, including **up and down**. Hold **Shift** to move in whole metres.

![Two objects selected with the Move tool](images/objects-move.jpg)

You can also type values in the inspector: **X**, **Y**, **Height**, **Heading**, **Pitch** and **Bank**, then press *Apply*. With several objects selected the inspector offers *Level ground under them* and *Delete*.

---

## Turning

Pick **Rotate** (E). From above, a round handle turns the object; in 3D, rings turn it about each axis, coloured like the axes. Hold **Shift** for steps of 15°.

![Rotating a house in 3D](images/objects-rotate.jpg)

MapWorks turns objects as OMSI does: first bank, then pitch, then heading. A positive pitch lowers the front.

---

## The object library

Press **3** or choose **Objects** in the toolbar.

- **Tabs**: *In map* (objects this map uses), *Favorites*, *Library* (all *Sceneryobjects* folders of your installation), and a tab for each category such as trees, buildings, signs, stops and lights.
- **Search** finds objects by name.
- A **preview** shows each object. Click the star to make it a favourite.
- **Hide DLC objects** leaves out objects that need an add-on.

---

## Placing

1. Open the library (3) and click an object. A preview follows the pointer.
2. Click into the map to place it. **Shift+click** keeps placing; **R** turns the preview; **Esc** stops.

Objects are added at the end of their tile's file, so nothing else in the map shifts.

---

## Attached objects

Signs, lamp heads and similar objects **snap to the attachment points** of masts and other objects when you place them near one. They are saved as attached objects of the one they snap to.

Select an attached object, or any object, and the inspector shows **Change type...** (choose another object in the library; place, orientation and labels stay) and **Labels** (the text lines of a sign or plate; **Apply labels** writes them). Both also work in a [chrono variant](Chrono-Variants).

---

## Deleting

Select and press **Del**. If other parts of the map still refer to the object, MapWorks refuses and says which. Deleting an object also takes the rules, variable parents and terrain records that follow it in its tile.

---

## Across tile borders

An object that you move over a tile border **moves into that tile** and takes along what belongs to it there: attached objects, entry points and chrono choices. What cannot go along stays with the object in its old tile, with coordinates outside it.

---

[Back to Features and Functions](Features-and-Functions)
