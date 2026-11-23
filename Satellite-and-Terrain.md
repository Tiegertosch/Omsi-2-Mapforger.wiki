# Satellite and Terrain

**View > Satellite and terrain...** puts your map on the Earth. It lays aerial pictures under the tiles, takes the ground's heights from open elevation data, and lets you line up your own scans and old plans. The result is a map you can trace roads and buildings on, from above or in 3D.

![A map with aerial pictures and real terrain, in 3D](images/satellite-overlay-3d.jpg)

> This page describes the window as it is after version 1.0. It has four tabs now, and maps without world coordinates can be placed exactly: by a reference point and its coordinates, by a scale, or by fitting two points. Pictures you have loaded move along while you adjust.

**On this page:** [Before you start](#before-you-start) · [Quick start](#quick-start) · [The window at a glance](#the-window-at-a-glance) · [Place tab](#place-tab) · [Pictures tab](#pictures-tab) · [Terrain tab](#terrain-tab) · [More tab](#more-tab) · [Seeing the result](#seeing-the-result) · [Questions and answers](#questions-and-answers) · [Limits](#limits)

---

## Before you start

- **You need a project.** Pictures, heights and the map's place are kept in your project, never in OMSI's map folder, and they are **not exported**. Save the map first with *File > Save map project as...*; maps made with MapWorks have a project already. Without one the window tells you so.
- **Maps with world coordinates place themselves.** Maps such as Berlin-Spandau (`[worldcoordinates]`) have tiles that are real Web Mercator tiles, so they lie on the Earth by themselves. The Place tab says so, and you can go straight to the Pictures tab.
- **All other maps need a place.** Classic OMSI maps (300 m tiles) know nothing about where on the Earth they are meant to be. You tell MapWorks once; the Place tab is for that.
- **You need an internet connection** to search for a place and to load pictures and heights. Downloaded map tiles are kept in `%LOCALAPPDATA%\OMSI MapWorks\Cache\Tiles`, so nothing is downloaded twice.
- **No API key is needed.** Pictures come from Esri World Imagery or from official orthophotos of several countries. Mapbox, MapTiler and your own tile server work too, with your own key (see [More tab](#more-tab)).

---

## Quick start

1. Open **View > Satellite and terrain...**. A map without a place opens on the **Place** tab.
2. Type a town, a street or an address into the search field and press *Find*. Click the right result.
3. Press **Place the map here** and click on the world map where the middle of your map should lie. Set **North turned** if the map's north is not true north.
4. Go to the **Pictures** tab and press **Load for all tiles**. Tick *Also load terrain heights* first if you want the heights too.
5. Zoom into the map. Where the pictures do not match yet, use [Exact place](#exact-place) or [Fit by two points](#fit-by-two-points) on the Place tab and watch the pictures move along.
6. When the pictures sit right, press **Load for all tiles** once more to cut them anew for the final place.

---

## The window at a glance

The window is one column with four tabs. Only the tab you need is open; loading progress stays in view below the tabs whichever tab you are on.

| Tab | What it is for |
|---|---|
| **Place** | Where the map lies on the Earth: search, world map, exact place, fit by two points |
| **Pictures** | Aerial pictures: the source, loading them, how opaque they lie |
| **Terrain** | Terrain heights from the world: loading them and the options for them |
| **More** | Your own pictures, keys and tile servers, and the disk space of the zoom copies |

The first time you open the window for a map it starts on **Place** while the map has no place, and on **Pictures** once it has one. After that it keeps the tab you left it on.

---

## Place tab

![The Place tab on first opening: search, world map and Place the map here](images/satellite-place-first.png)

The first thing you see is only what you need to put the map on the Earth: a search field, the world map and *Place the map here*. *Exact place* and *Fit by two points* are folded away underneath.

### Finding the place

Type a town, a street or an address and press *Find* (or Enter). MapWorks asks OpenStreetMap's Nominatim, at most one request a second. Click a result and the world map jumps there and marks it.

### Putting the map there

![The Place tab with the map placed: the white outlines are the map's tiles, the orange one is the reference tile](images/satellite-place-placed.png)

1. Press **Place the map here**. The button asks you to click.
2. Click on the world map where the map should lie. The **orange tile**, the middle tile of your map, goes there, and the map's other tiles appear around it as white outlines. The line under *North turned* names the tile and the place: for example *Orange tile 1, 0: 47.491700°, 11.095500°*.
3. **At the middle** lays the orange tile's middle on the middle of the world map you see now, which is handy after a search.
4. **North turned (°)** says how far the map's north is turned from true north, clockwise. Many OMSI maps are drawn at an angle; if the roads in the pictures run at an angle to yours, this is the first thing to change.

The world map is only a coarse way to place the map: a click is good to a few tens of metres. For more, use *Exact place* or *Fit by two points*.

Placing the map again later moves it to the new spot and keeps its turn, its scale and its reference point.

### Exact place

![Exact place unfolded: reference point, its coordinates, scale and moving the map](images/satellite-exact-place.png)

Open **Exact place: reference point, scale, moving** when the click on the world map was not exact enough. It works with a **reference point**: a point of your map (a crossing, a corner of a building) that stays where it is on the Earth while you turn and scale the map around it.

- **Pick on the map** then click a point in your map. That point becomes the reference point. *Choosing it does not move the map:* the point keeps the latitude and longitude it has now. The line above the buttons says where it lies: *Tile 1, 0, 0 m east and 0 m north of its middle*.
- **Middle of its tile** makes the middle of the reference point's tile the reference point again.
- **Lies at** is the reference point's latitude and longitude. Type or paste where the point really lies, and the map moves there. MapWorks reads what web maps copy:
  - `52.5200, 13.4050`
  - `52.52 13.405`
  - `52,52; 13,405`
  - `52.52° N, 13.405° E` (S and W make a number negative)

  *Tip:* in Google Maps, right-click a point; the first entry of the menu is its latitude and longitude, and a click copies it. Any web map or GPS tool that shows coordinates will do.
- **Scale** is how many metres of ground one metre of your map covers. 1 means the map is drawn true to scale; 1.2 means it is drawn 20 % too small.
- **Move the map** with *West*, *East*, *North* and *South* moves the map on the Earth by the metres in the box beside them (1 m to begin with). Click again and again to nudge it, with the pictures following at once.

Turn and scale always work around the reference point, so pick it at a place you can identify well and leave it there.

### Fit by two points

![Fit by two points: the two points are marked in the map, with the positions pasted in](images/satellite-fit-two-points.jpg)

This is the most exact way to place an existing map, and it needs no numbers from you except two positions. Open **Fit by two points** and:

1. Press **Pick point 1** and click a point of your map that you can find on a web map as well, such as a crossing or the corner of a building. The window says where in the map it lies.
2. Look the same point up in a web map, and paste its latitude and longitude into the field below.
3. Do the same for **Pick point 2**. Choose a point far from the first one, several hundred metres away if the map allows; the farther apart they are, the better the fit.
4. Tick **Fit the scale too** if the map may not be true to scale. Leave it off if you trust the map's scale and want it only moved and turned.
5. Press **Fit the map**.

MapWorks then moves the map so that the first point lies at its position, turns it by the direction between the points, and, if ticked, scales it by their distance. The two points are marked in the map with an orange ring and cross while the window is open, and the status line reports the result: *The map is fitted: north turned -0.97°, scale 1.01…*.

### Your pictures follow along

Every change to the place (a click on the world map, a coordinate you paste, the scale, a nudge, a fit) moves the pictures you have loaded **at once**, so you see on your own roads whether they fit. Nothing is loaded again meanwhile.

| Before | After moving the map 60 m east and 30 m north |
|---|---|
| ![Pictures before moving](images/satellite-follow-before.jpg) | ![Pictures after moving](images/satellite-follow-after.jpg) |

This is a preview. The edges of the moved pictures show, and the **terrain heights do not follow**. When the place is right, press **Load for all tiles** again (and *Load heights only* if you use heights) to cut the pictures and heights anew for it.

---

## Pictures tab

![The Pictures tab after loading: source, size, loading and the overlay](images/satellite-pictures-loaded.png)

### Imagery

- **Source** is where the pictures come from. *The sharpest here* asks every source at the middle of your map and takes the one with the finest pictures there. The others are *Esri World Imagery* (the whole world), official orthophotos of Berlin, Brandenburg, North Rhine-Westphalia, Bavaria, Lower Saxony, the Netherlands, Switzerland, Austria, France and New York State, Mapbox and MapTiler (with a key), your own tile servers, and *OpenStreetMap map (vector)*, which draws the map as openstreetmap.org shows it, with the names of streets and stops, to build over by eye. The line below shows what the source gives: for example *Esri World Imagery, zoom 19, 0.20 m a pixel, 1536 px a tile*.
- **Picture of a tile** is how many pixels each tile's picture keeps: *Every pixel (up to 4096)*, or 1024, 2048 or 4096. Large pictures are sharp when you zoom in but take more disk space and time.
- **Also load terrain heights** takes the heights with the pictures (see [Terrain tab](#terrain-tab)).
- **Load for all tiles** loads the pictures (and heights) for every tile, the ones near the middle first. **For the selected tile** does that for the tile you selected in the map; select one first.
- **New tiles get pictures by themselves** gives every tile you add to the map its picture at once, and its heights too if *Also load terrain heights* is ticked.

While loading, the footer under the tabs shows the progress with a **Cancel** button; the tiles done so far stay. Pictures are laid over the ground one tile at a time as they arrive.

### Overlay on the ground

- **Show** switches all pictures on and off.
- The **slider** sets how opaque they lie, from 0 to 100 %.
- Each tile has its own *Picture on the ground* section in the inspector when you select it: show it or hide it, and make it more or less opaque than the others.

Under the map, a line names the source of the pictures you see, as the sources ask. The pictures stay in your project and are not exported; check a source's terms before you share pictures made from it.

---

## Terrain tab

![The Terrain tab after loading heights for one tile only: its neighbours step at the edge](images/satellite-terrain-edges.png)

Terrain heights come from open data (Mapzen Terrain Tiles on AWS Open Data: SRTM, USGS 3DEP, GMTED2010, ETOPO1, Copernicus EU-DEM and others), one height every 5 m. Single pixels that stand far off their neighbours (a pit of 200 m, say) are replaced by the median of their neighbours; every other height stays as it is.

- **Load heights only** loads the heights for every tile without the pictures. The heights replace the shaped ground of those tiles; **Ctrl+Z takes them back** in one step. Roads you have built are fitted to the new ground.
- **Relative: the middle tile's mean height is 0 m** takes the mean height of the middle tile off all heights, since most OMSI maps lie near 0 m. Turn it off to keep the height above the sea. The line below says what was taken off, for example *Taken off: 704.89 m*. It is kept, so tiles you load later meet the earlier ones.
- **Level water** lays water flat, because the elevation data is often wrong over water: flat blocks tens of metres too high, or deep pits. MapWorks looks up lakes, rivers, docks and the sea (coastlines) in OpenStreetMap and lays each body of water flat: its surface is taken from its banks, and the bed lies 1.5 m under the surface, like the bed of the Lake / river brush. One body of water gets one surface, the same in every tile. It is ticked to begin with. When the heights are loaded the message names the surface, for example *water levelled: 1 body with the surface at 2.1 m*. It needs a connection to OpenStreetMap; if there is none, the heights load as they are and the message says so.
- **Raise all by (m)** adds a height to everything.
- **Smoothing (m)** smooths each height with its neighbours over that many metres (10 to begin with); 0 for none.
- **Measure again** measures the middle tile's mean height anew the next time you load. Tiles loaded before may then step at their edges.

The water itself is not added to the tiles. In the inspector of a tile, **Add water** proposes the surface of the levelled water for tiles that have some (see [Terrain](Terrain#water)).

If you load heights for only some tiles, their neighbours still have their old ground and **step** at the shared edge. The footer then says, for example, *4 tile(s) beside the loaded heights were not loaded: the ground steps at their edge.*

- **Fit their edges** pulls the neighbours' edge to the loaded heights, fading out over 60 m into the tile. Ctrl+Z takes it back.
- **Leave them** keeps the step.

---

## More tab

![The More tab: own pictures, keys, your own tile server and the disk space of the zoom copies](images/satellite-more.png)

### Own pictures

A scan, a screenshot or an old plan can lie under your map too, without any place on the Earth.

1. Enter the tiles it should cover: **Tiles from** x, y **to** x, y (the south-west and the north-east tile).
2. Press **Load image file over these tiles...** and choose a JPEG, PNG, BMP or TGA file. The picture is stretched over those tiles, and a copy stays in your project.
3. Pick the picture in the list that appears and line it up: **Turn left 90°** / **Turn right 90°** or a free **Turn (°)**, **Mirror left-right** and **Mirror top-bottom**, **East (m)** and **North (m)** to move it, and **Size**. *Reset* stretches it over its tiles again; *Remove* takes it off the tiles and out of the project.

An own picture lies over the aerial picture of the same tile; the aerial picture stays kept and comes back when the own picture is removed. When you zoom in, the part of an own picture near the view is cut again at the picture's full resolution.

### Keys for more sources (optional)

Everything works without a key. With your own free key, **Mapbox Satellite** and **MapTiler Satellite** may be sharper in some places. A key stays on your computer, never in a project, so a project you pass on contains none.

### Your own tile server

Add a server by **Name**, **URL** and **Attribution**, and its **Finest zoom**. For tile servers (XYZ or WMTS) the URL contains `{z}`, `{x}` and `{y}`; for a WMS tick the box and use `{bbox}` (EPSG:3857), `{width}` and `{height}`. `{key}` is replaced by your key. The server then appears in the *Source* list.

### Disk space

When you zoom in far, MapWorks shows the **full-size picture** of the tiles near the view. To make that smooth it keeps a compressed copy of each full picture, made while the pictures are loaded. These **zoom copies** are about 7 MB a tile for a 3,300 px picture, so they are not kept in your project but in a cache folder on your computer, `%LOCALAPPDATA%\OMSI MapWorks\Cache\Sharp`:

- The folder is held below **2 GB**. When it is full, the copies used longest ago go first.
- The line shows how much they take now, for example *290 MB of 2.0 GB*. **Clear** deletes them all.
- Deleting is safe. A tile whose copy is missing makes it again the first time it comes near the view, which takes about half a second.
- If you want to keep them small, set *Picture of a tile* to 1024 before loading: such pictures need no zoom copy.

---

## Seeing the result

- **From above**: the aerial pictures lie over the ground and under the roads and objects. Zoom in and the pictures stay sharp.
- **In 3D**: switch on **3D** in the bottom bar. The pictures follow the terrain when heights are loaded.
- **Hide or fade them** with *Show* and the slider on the Pictures tab when you want to see the map's own ground textures.

![A map from above with the aerial pictures under the roads and objects](images/satellite-overlay-2d.jpg)

---

## Questions and answers

**The pictures do not line up with my roads.** Open *Exact place* or *Fit by two points* on the Place tab. Fitting two points far apart is the most reliable. Check **North turned** too: a map drawn at an angle cannot match until it is turned.

**The pictures are shifted or look blurry after I changed the place.** They follow the change as a preview. Press *Load for all tiles* again to cut them for the new place.

**My map is not true to scale.** Tick *Fit the scale too* in *Fit by two points*, or set **Scale** under *Exact place*.

**The map's tiles do not all get pictures.** The *Source* may have no pictures at that place. Choose *The sharpest here* or another source. Tiles outside the source's area stay without pictures.

**The ground at the water is jagged, or there is a deep pit.** That is in the elevation data. Load the heights again with *Level water* ticked. A tile that still looks wrong can be shaped with the [Terrain](Terrain) brushes.

**Heights do not match the pictures after I moved the map.** The heights stay where they were loaded. Load them again with *Load heights only*.

**The pictures take much room.** Pictures and their smaller copies stay in your project; the zoom copies live in the cache folder and are limited to 2 GB (see [Disk space](#disk-space)). Lower *Picture of a tile* for fewer pixels.

**Can I use Google's pictures?** No. Google does not hand out satellite pictures to accounts billed in the European Economic Area, does not allow pictures to be stored, and charges for every session.

---

## Limits

- Pictures and heights come from the internet; without a connection only what is already in the project and in the cache can be shown.
- The place is a flat approximation around the reference point: it is exact there and good to decimetres a few kilometres away. Very large maps may need *Fit by two points* with two points far apart.
- Terrain heights have a 5 m grid and come from open data of varying detail, so small features such as embankments are not in them.
- *Level water* gives each body of water one surface: a long river that really falls is too flat over some kilometres, and rivers that OpenStreetMap only has as a line are not levelled.
- Moving the map moves the pictures at once but not the heights; load the heights again after moving.
- The pictures from a source are covered by that source's terms. Check them before you share pictures or a map made with them.
- Pictures are not exported with the map; they are for tracing and checking in MapWorks.

[Back to Features and Functions](Features-and-Functions)
