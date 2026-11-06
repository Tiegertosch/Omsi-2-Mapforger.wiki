# Features and Functions

This page explains everything OMSI MapWorks can do, in the order you will usually meet it. Every tool says in the status line at the bottom what a click will do next; when something cannot be done, it says why.

---

## Installing, Updating and Removing

- **Install**: run `OMSI-MapWorks-<version>-Setup.exe` from the [releases](https://github.com/Tiegertosch/Omsi-2-Mapforger/releases). It installs for you alone and needs no administrator rights. The folder is `%LOCALAPPDATA%\Programs\OMSI MapWorks` unless you choose another; a folder that already holds other files gets a folder *OMSI MapWorks* of its own inside it. Tick whether you want a Start menu and a desktop shortcut. Installing over an older version replaces it; projects, maps and settings stay.
- **Updates**: MapWorks looks for a new release on GitHub when it starts, once a day at most, and tells you only when there is one; *Help > Check for updates...* looks at once. The window shows the new version and its notes. *Install and restart* downloads it, checks it, closes MapWorks, swaps the program files and opens your project again; if a file cannot be replaced, the old version comes back and the status line says why. *Skip this version* stops reminders for that version; untick *Check for updates when MapWorks starts* to look only by hand. If MapWorks may not write into its folder, the window offers the release page instead.
- **Remove**: in Windows' *Settings > Apps*, choose *OMSI MapWorks > Uninstall*, or run `Uninstall OMSI MapWorks.exe` in its folder. It removes the program, its shortcuts and its entry; your projects, maps and settings stay. A copy of MapWorks that was unpacked by hand rather than installed is left alone: delete its folder yourself.
- **Without the setup**: the release's `OMSI-MapWorks-<version>-win64.zip` holds the same program; unpack it anywhere and start `OMSIMapWorks.exe`. Updates work there too, as long as MapWorks may write into the folder.

---

## Getting Started

When MapWorks starts, it offers three ways in:

| Card | What it does |
|---|---|
| **Open project** | Continues a MapWorks project (`.omproj`). |
| **Open OMSI map** | Opens the `global.cfg` of a map in your OMSI installation to look at it. |
| **New map** | Starts an empty map with its first tile, based on a map of your installation as a template. |

MapWorks treats two kinds of maps differently:

| | Maps made with MapWorks | Other maps (base game, add-ons, maps of others) |
|---|---|---|
| **Editing** | Open ready to edit, right after *New map* or *Open OMSI map*. | Open to look at; *File > Save map project as...* makes them editable. |
| **Project** | Made for you under `Documents\OMSI MapWorks\Projects`, or the project you used for the map before. | Saved where you choose. |
| **Export** | Back into the map's own folder, under its own name. | Into a separate folder next to the original, such as `<Map> (MapWorks)`. |

A **project** is a small `.omproj` file that points to the map, and a `.workspace` folder beside it where all your changes go until you export. **File > Export to OMSI...** then writes the map with your changes, and that is what you drive in openOMSI or OMSI 2.

MapWorks knows its own maps by the file `mapworks-map.txt` it puts in every new map folder; maps made with earlier versions are known by the line "Created with OMSI MapWorks" in their `signalroutes.cfg`.

The **File** menu holds: *New map...*, *Open MapWorks project...*, *Save map project as...*, *Export to OMSI...*, *Open OMSI map...*.

---

## The Window

- **The map** fills the whole window. Panels float over it and can be folded away.
- **Project browser** (left): the map's name, its tiles with their objects and splines, the chrono variants and general information. A tile marked *edited* has changes in your project.
- **Inspector** (right): what you selected, with its values, connection points, AI paths and rules.
- **View bar** (top right): *Fit* the whole map, zoom out and in, and switch *Textures*, *3D*, *Routes* and *Paths* on or off.
- **Toolbar** (bottom): the editing tools, each with its key. Only finished tools are shown.
- **Status line** (bottom): what just happened and what a click will do.
- **Menus**: *File*, *Edit* (place object, delete selection, fit terrain to built roads again, test junctions, undo and redo), *View* (project browser, inspector, *Satellite and terrain...*, the legend of colours), *Tools* (map check) and *Help* (a short guide).

---

## Viewing a Map

- **From above**: the ground textures, roads, tracks and objects of the map, as OMSI draws them. Large maps with OMSI world coordinates, such as Berlin-Spandau, work as well.
- **Textures off**: a plain map in colours, explained under *View > Colours in the view from above* (splines, objects, trees, wires, fences, bus routes and stops, the selection).
- **3D**: the same map in perspective. Right drag turns the view, middle drag moves it, the mouse wheel zooms. Objects can be selected, moved and turned in 3D too.
- **Routes**: the timetable's lines, their stops and the lanes their trips follow; a line can be highlighted.
- **Paths**: the paths that AI traffic and pedestrians use, by kind and direction, with their right of way; see [AI Traffic](#ai-traffic).
- **Object origins**: objects are marked as base game, DLC or user content, read from Steam's own file lists.

---

## Checking a Map

**Tools > Map check** writes a report on the loaded map, topic by topic: import, spline connections, IDs, entry points, attachments, files, timetable, chrono variants, DLC objects, junctions, objects made in MapWorks and chain offsets. Each finding links to its tile. *Copy report* puts the whole report on the clipboard.

---

## Objects

| Tool | Key | What it does |
|---|---|---|
| **Drag** | Q | Select objects and drag them freely. |
| **Move** | W | Move the selection along axis arrows, including up and down. Hold Shift for whole metres. |
| **Rotate** | E | Turn the selection: a round handle from above, rings in 3D. Hold Shift for 15° steps. |
| **Delete** | Del | Delete the selection. MapWorks refuses while other parts of the map still refer to an object, and says which. |
| **Objects** | 3 | Opens the object library. |

- **Selecting several objects**: Ctrl+click adds or removes an object; Ctrl+drag on empty space selects all objects in a box. Dragging one selected object moves all of them; several objects turn together round their middle.
- **Across tile borders**: an object moved over a tile border moves into that tile and takes along what belongs to it there, such as attached objects, entry points and chrono choices.
- **Object library** (key 3): browse the *Sceneryobjects* folders of your installation, the objects used in this map or your favourites, search by name, click one and click into the map to place it. A preview shows each object.
- **Attached objects**: signs, lamp heads and similar objects snap to the attachment points of masts and other objects when you place them near one.
- **Undo and redo**: Ctrl+Z and Ctrl+Y, for every change.

---

## Roads

Press **R** for the road tool. Click to start a road, click again for each point, Esc ends it. Clicking a free road end or a junction's connection point continues from there.

**Choosing a road**: the road menu lists all road profiles (`.sli`) of your installation with a picture of each, in tabs: *In map*, *Favorites*, *One-way*, *2 lanes*, *3-4 lanes*, *5+ lanes*, *Median*, *Rail*, *Paths*, *Other* and *My roads* (your own road types). A search field finds roads by name.

**Options**:

| Option | Choices |
|---|---|
| **Mode** | *Straight*: every click ends a straight piece; a turn off a straight road is rounded with the *Corner radius*. *Curved*: first a control point, then the end, as a smooth curve. *Free*: each piece bends on from the last. |
| **Snap** | *Roads* (free road ends and connection points), *90°* (right angles to the road you continue or a road nearby), *Guides* (lines in line with and square to nearby road ends). |
| **Heights** | *Terrain* (follow the ground), *Smooth*, *Manual* with an end height; a warning above a set gradient. |
| **Fit terrain** | Shapes the ground to the new road. |
| **Make junctions** | Builds junctions where the road crosses or ends on other roads (see [Junctions](#junctions)). |
| **Parallel** | *Off*, *Left*, *Right* or *Both*, with a *Distance* and *Opposite way*: builds roads beside the road, for example the second carriageway of a dual road. Parallel roads also get crossroads of their own where they cross other roads. |

**Changing roads**: select a spline and drag its end to move it, or its middle handle to bend it; hold Alt to keep the joint free of kinks. The inspector sets the heights of both ends, and their neighbours follow. Roads of different widths that meet get a transition piece between them.

**Dual roads**: a road with a narrow median is one spline; at junctions its median ends in an island, optionally with a left-turn lane. For a wide median (about 20 m and more), build two one-way carriageways with *Parallel* and *Opposite way*; each gets its own junctions, with a piece of the cross street in the median.

---

## Road Types (Road Builder)

In the road menu, **New road type...** opens the road builder, modelled on Road Builder for Cities: Skylines II. Put a road together from lanes, side by side:

- **Lanes**: driving lanes in either direction, bus lanes, bike lanes, parking lanes, tram lanes (on their own or shared with cars), sidewalks, medians and shoulders, each with its width; drag to reorder, or start from a template.
- **Lines**: the line between each two lanes, chosen as on German roads (or your own choice), edge lines, and the surface of each lane.
- **Rows**: trees, street lights or other objects along a sidewalk, median, shoulder or parking lane, every so many metres, at the kerb, in the middle or at the far side, turned as needed. They are laid whenever the road is built.

MapWorks writes the type as an OMSI road profile with kerbs, levels, AI lanes and markings, and it appears under *My roads* to build straight away.

- The **pencil** under *My roads* opens a type again. **Save** changes it everywhere it is built, junctions and rows included, as one undo step; **Save as new type** keeps the old one; **Delete** removes a type nothing uses.
- **From the chosen road** takes any road of your installation apart into its lanes as a starting point.
- Bus lanes of your own types keep AI cars out by themselves.

---

## Junctions

With *Make junctions* on, a road that crosses another gets **crossroads**, and a road that ends on another gets a **T junction**. The junction is an object MapWorks makes for you, with carriageway, rounded kerbs, pavements and AI paths for every way through; the roads are cut and joined to it.

- **Turning an arm**: select a junction made in MapWorks and drag the handle on an arm to turn it; the roads follow.
- **Medians**: on a road with a median, the median ends at the junction as a raised island with a rounded nose and kerb; on a road with a median joined from one side only, the median and the far carriageway run straight through.
- **Left-turn lanes**: see [Left-turn lanes](#left-turn-lanes).
- **Right of way**: the main road gets the right of way automatically; see [Priority](#right-of-way-priority).
- **Edit menu**: *Create test junction / T junction / crossroads from road profile* makes a junction of one road profile to place anywhere.

---

## Road Markings

Select a junction made in MapWorks and press **M**. Orange dots are anchors at the carriageway edges, lane boundaries and median edges of each arm. The menu has four tabs:

- **Lines**: click an anchor, then another, to draw a line between them, straight or curved (*Curvature*). Styles: edge line, lane line, lane boundary, double boundary, broken edge line, stop line, give-way line, zebra crossing and yellow lines. A selected line can be changed, shortened (*Hide piece*) or deleted.
- **Areas**: restricted areas with hatching (with a *Stripe angle*) between lines.
- **Arrows**: direction arrows in German shape: straight, left, right, straight or left, straight or right, left or right, all ways. Click a lane to lay one; select it to change its kind or *Distance*. On an arm with a left-turn lane, arrows can be laid along the whole approach.
- **Favorites**: the styles you starred.

**Auto markings** suggests lines, stop and give-way lines, and arrows from the ways through you chose with the lanes tool. Y goes to the next style in its tab, Del deletes the selection, Esc lets go.

---

## AI Traffic

### Paths

**Paths** in the view bar shows the AI paths of roads and objects: roads, footpaths and tracks in their own colours, with arrows for their direction and a wider line for the right of way. Path ends that nothing joins are red; *Next open end* in the inspector jumps to the next one. Clicking a path shows its element, path and rules in the inspector.

### Right of Way (Priority)

Press **V** on any junction object. A sign on each arm switches between **main road** (priority 192), **normal** (no rule) and **give way** (64) with a click. *All arms normal* clears them. Junctions made in MapWorks give their main road the right of way by themselves.

### Lane Connections (Lanes)

Press **L** on a junction made in MapWorks. Dots are lanes leading in, rings lanes leading out. Click a lane in, then a lane out, to add or take away the way between them, for example for turning lanes. *Every way through* restores all ways, *No ways through* removes them all. *Auto markings* paints the arrows these ways need.

### Left-turn Lanes

In the lanes tool, under **Left-turn lanes**, each arm with a raised median at least 3 m wide can get a left-turn lane:

- **Taper (m)** and **Storage (m)** set how long the median takes to give way and how long the lane runs at full width (20 m and 30 m to begin with).
- **Add on arm n**, **Remove from arm n** and **Lengths above for arm n** change it, as one undo step.

The arm then reaches further out: the road is cut back to make room. A narrow island with a kerb stays beside the lane and leads back to the full median over the taper. The lane gets a lane boundary, a broken broad line along the taper and two left arrows. AI traffic turning left leaves the lane next to the median at the start of the taper; only the turn lane turns left, the other lanes go straight on or right.

### Traffic Rules

With *Paths* on, select a road or junction: **Traffic rules** in the inspector sets, for all lanes or the ones you click:

- a **speed limit** (km/h),
- the amount of **traffic** (default, none, low, half, high),
- whether **AI cars**, **AI buses** and **AI trucks** may use them.

Ctrl+click adds more road pieces; **Whole road** takes every piece between two junctions.

---

## Rows of Objects

Press **T** for the rows tool: point at a road and lay a row of objects along it, such as lamps, trees or bollards, on one or both sides, every so many metres, turned as you like. Select a row later to change its spacing or object, or delete it. Rows count from the road's chain offset, as openOMSI does.

---

## Terrain

Press **G** for the terrain tool, modelled on openMapper:

- **Brushes**: *Raise*, *Lower*, *Smooth*, *Flatten*, *Roughen* and *Lake / river*, with radius and strength.
- **Ramp**: an even slope between two points.
- **Level ground**: flattens the ground under the selected objects, for houses.
- **Water**: a tile's inspector adds water, sets its height or removes it; *Lake / river* digs and fills in one go.
- **Height map**: export the whole map's ground as a 16-bit PNG, or lay a PNG or TIFF height map over it, added or replacing, smoothed, between a lowest and highest height.
- **Roads stay fitted**: roads built with *Fit terrain* keep their ground. *Edit > Fit terrain to built roads again* fits it anew.

---

## Aerial Pictures and Real Terrain

**View > Satellite and terrain...** (with a project). **The full guide with pictures is on its own page: [Satellite and Terrain](Satellite-and-Terrain).** In short, the window has four tabs:

- **Place**: put the map on the Earth. Search a place and click on the world map, then make it exact: pick a reference point and paste its coordinates, set a scale, nudge the map by metres, or **fit two points** of your map to two positions. Pictures you have loaded move along while you adjust.
- **Pictures**: aerial pictures under the tiles from Esri World Imagery or official orthophotos, without an API key, or from Mapbox, MapTiler or your own tile server with your own key; up to 4096 pixels per tile, with full pictures when zooming in. Opacity for all pictures, and per tile in the inspector.
- **Terrain**: terrain heights from open elevation data, with the tile edges fitted to each other.
- **More**: lay your own scan or old plan over the tiles and line it up by eye, add keys and your own tile servers, see and clear the disk space of the zoom copies. A map drawn from OpenStreetMap data, with the names of streets and stops, is one of the sources on the *Pictures* tab.

The pictures stay in your project and are not exported.

---

## Map Tiles and New Maps

- **New map** makes a map from a template map of your installation.
- **Add a tile**: a plus appears beside the map's edge under the pointer; click it.
- **Delete a tile**: *Delete tile* in the tile's inspector (click twice to confirm). Road chain offsets and rows of the neighbours are kept right.

---

## Chrono Variants

The **Chrono** section of the project browser lists the map's chrono variants.

- Pick a **date** to see the map as it looks then.
- **New variant...** makes a variant that applies from a date on, such as road works; **Edit** opens an existing one.
- In a variant, **place, move, turn and delete objects**. The base map stays as it is; objects of the base map that a variant moves become copies with new IDs, as OMSI's own variants do.

---

## Saving and Exporting

- **Project**: `<Name>.omproj` plus the folder `<Name>.workspace` beside it. Saving is safe: every file is written to a temporary file first. Maps made with MapWorks get their project automatically under `Documents\OMSI MapWorks\Projects`.
- **Lossless**: whatever MapWorks does not understand stays in the files exactly as it was, with its encoding and line endings.
- **Export of a map made with MapWorks**: *File > Export to OMSI...* suggests the map's own folder and name. The new version is built beside the folder first and then put in its place; if that fails, the old version stays. Afterwards the project's workspace is empty again, since the map holds all your changes; undo keeps working.
- **Export of any other map**: *File > Export to OMSI...* writes `<Map> (MapWorks)` next to the original map, with a marker file `mapforge-export.txt`, and replaces only an earlier MapWorks export there. The original map is never written.
- **Made objects and road types** live in your OMSI installation under `Sceneryobjects\Mapforge\<project>` and `Splines\Mapforge\<project>`, so OMSI and openOMSI find them. Share them along with an exported map.

---

## Reporting a Bug

- **Help > Report a bug...** opens a form: a title, what happened, the steps that lead there and what you expected. **Open on GitHub** opens a new issue in your browser with everything filled in: your text, the MapWorks version, Windows, graphics card, processor and memory, the open map and the end of the log. Sign in to GitHub and press *Submit*; nothing is sent before that.
- **The whole log** cannot travel in the address. MapWorks writes it to `Documents\OMSI MapWorks\Bug reports\<time>` and opens that folder with the file selected: drag it into the issue's text box to attach it.
- **After a crash**, or after MapWorks hung and had to be ended, the form opens by itself at the next start, titled *MapWorks closed unexpectedly*. It sends the log of that session and Unity's crash report, if there is one.
- **Privacy**: your Windows user folder shows as `%USERPROFILE%`, and keys of picture sources as `***`. Untick *Attach the log* to send only your text and the system facts.

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| Q | Drag tool |
| W | Move tool (Shift: whole metres) |
| E | Rotate tool (Shift: 15° steps) |
| Del | Delete the selection |
| R | Road tool |
| T | Rows tool |
| G | Terrain tool |
| M | Markings tool |
| V | Priority tool |
| L | Lanes tool |
| 3 | Object library |
| Ctrl+Z / Ctrl+Y | Undo / Redo |
| Ctrl+click | Add to or remove from the selection |
| Ctrl+drag | Select in a box |
| Alt (dragging a road end) | Keep the joint free of kinks |
| Y | Next style in the markings tab |
| Esc | Step back, then leave the tool |
| Right drag / middle drag / wheel | Turn / move / zoom the 3D view |

---

## Current Limitations

- **Timetables** can be inspected but not edited.
- **Chrono variants** take objects only; roads, rules and timetables of a variant cannot be edited yet.
- **Parallel roads** are not yet built round a rounded corner into junctions, nor where the road ends on a road, junction or connection point.
- **Two carriageways with their own junctions** need about 30–35 m from carriageway middle to middle; narrower medians use one road with an island and, if wanted, a left-turn lane.
- **Tracks** run straight through junctions made in MapWorks; turning tracks are not made yet.
- MapWorks writes maps for **openOMSI**. Where openOMSI and OMSI 2 differ, openOMSI decides.
