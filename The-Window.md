# The Window

The map fills the whole window. Everything else sits on top of it or along its edges, and it can be folded away, so you always see as much of your map as you want. This page names the parts of the window.

![The MapWorks window: the map from above, the menu bar at the top and the bottom bar](images/window-overview.jpg)

**On this page:** [The parts](#the-parts) · [The bottom bar](#the-bottom-bar) · [The menus](#the-menus) · [Panels that open on demand](#panels-that-open-on-demand) · [The status line](#the-status-line) · [Size and scale](#size-and-scale)

---

## The parts

| Part | What it does |
|---|---|
| **Menu bar** (top) | *File*, *Edit*, *Tools* and *Help*. The name of the project is shown at the right. |
| **The map** | Your map from above or in 3D. It is where you select, drag and draw. |
| **Bottom bar** | The lists of the map, the views and the zoom on the left, the tools in the middle, and the round buttons for the other windows on the right. See below. |
| **Toolbar** (middle of the bottom bar) | The editing tools, each with its key. Only finished tools are shown. The active tool is orange. |
| **Status line** (bottom) | What just happened, and what a click will do next. |
| **Popups** | The lists of the bottom bar open above the bar, one at a time. Close them with the cross or by clicking the button again. |
| **Inspector** | Shows what you selected. It opens next to the selected element only when you ask for it; see [Project Browser and Inspector](Project-Browser-and-Inspector). |

---

## The bottom bar

The bar holds three groups:

- **Left: views and zoom.** *Routes* shows the bus stops and lines, *Paths* the AI paths, *Textures* switches the ground and object textures off, and *3D* shows the map in perspective. Below them: *Fit* shows the whole map, *minus* and *plus* zoom, and the button with the crosshair centres the selection.
- **Middle: the tools**, from Drag to Objects, with their keys (see [Keyboard Shortcuts](Keyboard-Shortcuts)).
- **Right: the lists and windows of the map.** Each opens its popup above the bar:
  - **Tiles**: the tiles of the map, with a search ([Map Tiles and New Maps](Map-Tiles-and-New-Maps)).
  - **Objects**: every placed object, with a search and groups ([Objects](Objects#the-objects-list)).
  - **Paths**: the AI paths ([AI Traffic](AI-Traffic#paths)).
  - **Lines**: the bus and rail lines, with the timetable and vehicle groups ([Timetables](Timetables)).
  - **Signal routes**: the routes of the rail signals, with their track and signals ([Signal Routes](Signal-Routes)).
  - **Chrono**: the variants of the map and their dates ([Chrono Variants](Chrono-Variants)).
  - **Map**: name, size, settings, parking list and traffic curves ([Map Tiles and New Maps](Map-Tiles-and-New-Maps)).
  - **Topology**: the contour lines ([Contour Lines](Contour-Lines)). A click switches them on or off; the right-click opens their settings.

The name of the project sits in the middle of the bar, and the status line runs under it.

---

## The menus

| Menu | What is in it |
|---|---|
| **File** | *New map...*, *Open MapWorks project...*, *Save map project as...*, *Export to OMSI...*, *Open OMSI map...* (see [Getting Started](Getting-Started)), *Object and spline folders...* (which folders of your installation the object and road menus read), and **Settings...** (language, interface size and the hiding of DLC content; see [Languages](Languages)). |
| **Edit** | *Place object...*, *Delete selection* (Del), *Fit terrain to built roads again*, the junction helpers *Create test junction*, *T junction* and *crossroads from road profile*, and *Undo* (Ctrl+Z) and *Redo* (Ctrl+Y). |
| **View** | **Inspector**, **Satellite and terrain...** (see [Satellite and Terrain](Satellite-and-Terrain)), **Road builder...** (see [Road Types](Road-Types)) and **Check map...** (see [Checking a Map](Checking-a-Map)). |
| **Tools** | The map check and the other tools of the map: the menu opens the same check as *View > Check map...*. |
| **Help** | **Check for updates...**, **Report a bug...** (see [Reporting a Bug](Reporting-a-Bug)) and **Wiki...**, which opens this manual in the browser. |

---

## Panels that open on demand

Some panels appear next to the map when you need them and float over it:

- the **options of the tool** you picked: the road tool, the terrain tool, the markings tool and the others;
- the **object library** (key 3) and the **Objects** window in its *Rows* mode (key T);
- the **road type window** ([Road Types](Road-Types)) and the **traffic light editor** ([Traffic Lights](Traffic-Lights));
- the **Satellite and terrain** window ([Satellite and Terrain](Satellite-and-Terrain));
- the **timetable**, the **line** and the **vehicles** windows ([Timetables](Timetables));
- **dialogs** such as the map check, New map, Settings, Report a bug and Update.

All dialogs look the same. The map stays still behind an open dialog. **Esc** closes the topmost one first.

---

## The right-click menu

Right-click an element on the map to see what you can do with it. The menu lists the actions that fit the element: *Properties...*, *Copy*, *Duplicate*, *Level ground*, *Delete* and, for a junction, *Markings...*, *Traffic rules...*, *Lanes...* and *Traffic lights...*. Items that cannot be used right now are greyed out, and the menu says why. See [Objects](Objects#the-right-click-menu).

![The right-click menu of a tile](images/context-menu.jpg)

---

## The status line

The line at the bottom says in plain words what just happened and what a click will do next. When something cannot be done, it says why, for example a road that is too short to cut for a junction, or a delete that other parts of the map still depend on. If a tool seems to do nothing, read the status line first.

In the view from above the status line also shows the height under the pointer while contour lines are on ([Contour Lines](Contour-Lines)).

---

## Size and scale

The interface follows the Windows display scale. **Settings > Interface size** makes it larger or smaller on top of that, in steps of percent, and 100 % follows Windows. Text, menus and dialogs stay inside the window; a window too small for the chosen size shows the interface smaller.

---

[Back to Features and Functions](Features-and-Functions)
