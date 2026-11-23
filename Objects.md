# Objects

Houses, trees, signs, street furniture: everything you place on a map is an **object**. This page covers selecting, moving, turning, placing and deleting objects, and the object library.

![The object library with the objects used in this map](images/objects-library.jpg)

**On this page:** [The tools](#the-tools) · [The objects list](#the-objects-list) · [The right-click menu](#the-right-click-menu) · [Selecting](#selecting) · [Moving](#moving) · [Turning](#turning) · [The object library](#the-object-library) · [Choosing the folders](#choosing-the-folders) · [Placing](#placing) · [Random heading](#random-heading) · [Copying and pasting](#copying-and-pasting) · [Attached objects](#attached-objects) · [Variable parent](#variable-parent) · [Models only the editor shows](#models-only-the-editor-shows) · [Deleting](#deleting) · [Across tile borders](#across-tile-borders)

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

- **Click** an object to select it. The inspector shows its values: position, height, heading, pitch and bank; see [Project Browser and Inspector](Project-Browser-and-Inspector).
- **Ctrl+click** adds an object to the selection or removes it.
- **Ctrl+drag** on empty space selects every object in a box.
- Dragging one selected object **moves all of them**. Several objects **turn together round their middle**.

---

## Moving

Pick **Move** (W). Arrows appear on the selection: drag one to move along that axis, including **up and down**. Hold **Shift** to move in whole metres.

![An object selected with the Move tool: its arrows move it along the axes](images/objects-move.jpg)

You can also type values in the inspector: **X**, **Y**, **Height**, **Heading**, **Pitch** and **Bank**, then press *Apply*. With several objects selected the inspector offers *Level ground under them*, *Randomize headings* (see below) and *Delete*.

---

## Turning

Pick **Rotate** (E). From above, a round handle turns the object; in 3D, rings turn it about each axis, coloured like the axes. Hold **Shift** for steps of 15°.

![Rotating a tree in 3D: the rings turn it around its axes](images/objects-rotate.jpg)

MapWorks turns objects as OMSI does: first bank, then pitch, then heading. A positive pitch lowers the front.

---

## The object library

Press **3** or choose **Objects** in the toolbar.

- **Tabs**: *In map* (objects this map uses), *Favorites*, *Library* (all *Sceneryobjects* folders of your installation), and a tab for each category such as trees, buildings, signs, stops and lights.
- **Search** finds objects by name.
- A **preview** shows each object. Click the star to make it a favourite.
- **Hide DLC objects** leaves out objects that need an add-on.
- A long tab shows its objects page by page: **Show … more of …** at the end adds the next page. The search lists its hits a moment after your last key, so typing stays quick even with many add-ons and a lot of community content.

### Choosing the folders

The **folder button** at the top of the object library (or **File > Object and spline folders...**) lists the folders of your installation: those right below *Sceneryobjects* and *Splines*, and below *Mapforge* one folder for each project with the junctions, road types and objects MapWorks made for it.

- **Untick** the folders you do not need, such as add-ons for other maps or the junctions of other projects, and press **Apply**. MapWorks no longer reads them, so the object menu and the [road menu](Roads#choosing-a-road) are quicker and shorter. **All** and **None** tick or untick a whole list.
- The folder of the **open project** always stays in, shown ticked and greyed out: new junctions and road types go there.
- Objects and roads the map already uses are still drawn and stay in the *In map* tabs.
- The folder button turns **yellow** while folders are left out; its tooltip says how many.
- The choice is kept on this computer, for each OMSI installation. New folders, such as a freshly installed add-on, are read until you untick them.

---

## Placing

1. Open the library (3) and click an object. A preview follows the pointer.
2. Click into the map to place it. **Shift+click** keeps placing; **R** turns the preview; **Esc** stops.

Objects are added at the end of their tile's file, so nothing else in the map shifts.

---

## Random heading

Tick **Random heading** in the object library, and every object you put down gets a heading of its own. Trees and bushes look more natural that way. The heading field shows the heading the next object will get.

To turn objects that stand already, select them and press **Randomize headings** in the inspector: each gets a new random heading, as one undo step. Positions stay as they are.

---

## Copying and pasting

- **Ctrl+C** copies the selected objects, with the objects attached to them.
- **Ctrl+V** shows the copies as outlines at the pointer. **R** turns them together, a click puts them down, **Shift+click** keeps them in hand for more, **Esc** stops.
- **Ctrl+D** copies and puts the copies **5 m aside** at once.

The copies keep their labels (the text of a stop sign or a line plate), pitch and bank, rules and attached objects, all with new IDs. They do not keep a [variable parent](#variable-parent): a copied traffic light would otherwise still belong to the crossing it was copied from. They can land in another tile. A paste is **one undo step** and happens all or not at all. With *Random heading* ticked, each object of the pasted group gets a heading of its own.

**Junctions made by MapWorks cannot be copied**, because each has its own object file; the status line says how many were left out. In a [chrono variant](Chrono-Variants) only the objects themselves are pasted, without attached objects and rules.

---

## Attached objects

Signs, lamp heads and similar objects **snap to the attachment points** of masts and other objects when you place them near one. They are saved as attached objects of the one they snap to.

Select an attached object, or any object, and the *Type and labels* group of the inspector shows **Change type...** (choose another object in the library; place, orientation and labels stay) and **Labels** (the text lines of a sign or plate; **Apply labels** writes them). Both also work in a [chrono variant](Chrono-Variants).

---

## Variable parent

Some objects show or run the data of another element, their **variable parent**. A traffic light names its crossing this way (its first label is the number of the light), a departure display its bus stop.

Select the object and open the **Variable parent** group of the inspector. It says where the object takes its data from, such as *Takes its data from object #12 (…)*, or *No variable parent.*

- **Set**: type the ID of the parent into *Parent ID* and press *Set*. An empty field takes the parent away.
- **Pick in map**: click the object that becomes the parent. **Esc** stops. Attached objects and rows of objects can be given by their ID.
- **Show parent** selects the parent in the map.
- **Remove** takes the parent away.

Each change is **one undo step**. The parent must lie in the same tile or in a tile next to it. An attached object has the same row under *Attached objects*. While the parent is named by an object, MapWorks will not delete it; the [map check](Checking-a-Map) says when a parent is missing.

MapWorks does not check whether the parent is the right kind of element, such as a crossing or a stop. In a [chrono variant](Chrono-Variants) the group is not there.

---

## Models only the editor shows

Some objects are made for OMSI's editor and the game does not show them: the box of an [entry point](Entry-Points), bus stop markers, car parks and sound fields. MapWorks draws them see-through, as OMSI's own editor does, so you can find and place them.

---

## The objects list

The **Objects** button of the bottom bar lists every object placed on the map, with a search. It opens as a popup above the bar.

![The Objects popup, grouped by type](images/objects-list.jpg)

- **Find an object** filters the list. Type part of a file name or folder, an ID, or a tile such as `2,-1`; several words must all match.
- **By type**, **By tile** and **Flat** group the list: one group per object file, the most used first; one group per tile; or one list by name.
- **Base game**, **DLC** and **Other** show or hide the objects of each origin. *Other* means freeware, your own objects and add-ons bought outside Steam. **Settings** can hide DLC content in every list except the map's own; see [Languages](Languages) for the other settings.
- Click an object to select it and show it in the map. The line of a group shows how many objects it holds.

---

## The right-click menu

Right-click an object, a spline, a tile or a row to open its menu, at the place of the pointer. The entries depend on what you clicked:

- **Objects:** *Properties...*, *Copy*, *Duplicate*, *Level ground*, *Randomize headings*, *Labels...*, *Change type...*, *Delete*. A junction also offers *Markings...*, *Traffic rules...*, *Lanes...* and *Traffic lights...*; an entry point offers *Rename entry point...* and *Delete entry point*; a bus stop offers *Rename bus stop...*.
- **Splines (roads):** *Heights...* and *Delete spline*; in a chrono variant *Delete in variant* and *Change type in variant...*.
- **Rows:** *Edit row* and *Delete row*.
- **Tiles:** *Tile properties...*, *Paste here* and *Revert tile edits*.

An entry that cannot be used right now is greyed out, and the menu says why, for example that only junctions made with MapWorks can be changed, or that the map is read-only.

---

## Deleting

Select and press **Del**. If other parts of the map still refer to the object, MapWorks refuses and says which. Deleting an object also takes the rules, variable parents and terrain records that follow it in its tile.

---

## Across tile borders

An object that you move over a tile border **moves into that tile** and takes along what belongs to it there: attached objects, entry points and chrono choices. What cannot go along stays with the object in its old tile, with coordinates outside it.

---

[Back to Features and Functions](Features-and-Functions)
