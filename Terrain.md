# Terrain

Press **G** and shape the ground with brushes: raise hills, dig a lake, lay a ramp. The tool is modelled on openMapper. For real heights from the world, see [Satellite and Terrain](Satellite-and-Terrain#terrain-tab). To see the shape of the ground before you shape it, switch on the [contour lines](Contour-Lines).

![The terrain tool in 3D, with the brush ring over the ground](images/terrain-tool.jpg)

**On this page:** [The brushes](#the-brushes) · [Ground textures](#ground-textures) · [Ramp](#ramp) · [Water](#water) · [Level ground](#level-ground) · [Height maps](#height-maps) · [Exporting the terrain of a tile](#exporting-the-terrain-of-a-tile) · [Roads stay fitted](#roads-stay-fitted)

You need a **project** ([Getting Started](Getting-Started)). Every stroke is one undo step.

---

## The brushes

Choose a brush in the *Terrain* panel, then **hold the left mouse button over the ground**. The ring shows how far the brush reaches; it works fully in the middle and softly towards its rim.

| Brush | What it does |
|---|---|
| **Raise** | Raises the ground under the brush while the button is held. |
| **Lower** | Lowers it. |
| **Smooth** | Evens the ground out towards the average around each point. |
| **Flatten** | Brings the ground to one height: where the stroke starts, or the height you type in **Flatten to (m)**. |
| **Roughen** | Adds the gentle rolls and dips of a natural field. |
| **Lake / river** | Digs a lake or a river bed; see [Water](#water). |
| **Ramp** | An even slope between two points; see below. |

Two sliders set the brush: **Radius** (3 to 150 m) and **Strength** (how fast it works while the button is held).

**The ground never rises through a road beside it.**

---

## Ground textures

The **Paint** tab of the terrain window paints the ground textures of the map with a brush from 1 m across:

- **Paint** lays the chosen texture on and takes textures painted over it away under the brush.
- **Erase** takes the chosen texture away, so the one beneath shows.
- **Soften** blurs the edge of the chosen texture for a soft transition.
- **Hardness** sets how much of the brush's radius paints fully; the rest fades out.
- **Cover tile** turns the pointer into a paint bucket: click a tile to cover it completely with the chosen texture. **Clear tile** takes the texture off a tile the same way. Click the button again or press **Esc** to stop.
- **Add texture...** adds a texture from the Texture folder of your OMSI installation to this map.

The texture tiles of the tab show the textures the map uses; click one to choose it.

---

## Ramp

Choose **Ramp**, **click where the slope starts and where it ends**: the ground between becomes one even slope, as wide as the brush. Both ends must lie on terrain; otherwise the status line says *No ramp: both ends must lie on terrain*.

---

## Water

- **Lake / river** digs a bed under the water of the tile, or 0.3 m under the ground where the stroke starts, and lays water on the tiles it reaches. **Water depth (m)** sets how deep it digs (1.5 m to begin with). It digs; it never fills.
- In the **Tile tab of the inspector**, **Add water** gives the tile water at the height you type, and the same field changes the height later. A tile with water can have it removed there. For a tile whose heights were loaded from the world with *Level water* ticked, the field proposes the water surface that was levelled there, with a note; otherwise it proposes a metre under the lowest ground. See [Satellite and Terrain](Satellite-and-Terrain#terrain-tab).

![A lake dug with the Lake / river brush: the water has risen over the houses](images/terrain-lake.jpg)

---

## Level ground

Select one or more objects and press **Level ground** (or *Level ground under them* with several selected) in the inspector. It flattens the ground under them, which is what a house needs. See [Objects](Objects).

---

## Height maps

The *Height map* section of the terrain panel hands the whole ground to another program and brings it back; openMapper reads and writes the same pictures.

- **Export...** writes the ground of all tiles as a **16-bit grey PNG**, one pixel per terrain point, with its lowest and highest height in a `.txt` beside it.
- **Import...** lays a grey picture over all tiles, stretched to the map's outer edges: a PNG of 8 or 16 bits, or a **TIFF**; a TIFF of real heights brings its metres.
  - **Lowest** and **Highest** say which heights black and white stand for.
  - **Replace the ground** makes the picture's heights the ground. **Add to it** adds them to the ground as it is, as hills on a slope.
  - **Smoothing** averages each pixel with its neighbours: an 8-bit picture has only 256 steps of height, and smoothing hides them.

Roads and objects keep their heights, so it is best to do this before building. Roads fitted to the terrain are fitted again.

---

## Exporting the terrain of a tile

To use the ground of one tile in a 3D program, select the tile and press **Export terrain as .x...** in the *Tile* tab of the inspector. Choose where to save it. MapWorks writes the ground **as the map shows it**, with the roads fitted into it, as a **DirectX text mesh** (`.x`): 61 × 61 points with normals and texture coordinates over the tile, x east, y up, z north, the origin at the tile's south-west corner. The status line says how many points and triangles were written and the lowest and highest height.

The button is not there for a tile without terrain.

---

## Roads stay fitted

Roads built with **Fit terrain** keep their ground. The ground follows the **cant** of a road too: beside its high side it rises, beside its low side it falls, so no edge is left in the ground. Changing the heights or the cant of such a road fits the ground again.

After you change the terrain, **Edit > Fit terrain to built roads again** fits the ground to them anew. Use it once as well for roads that got their cant before version 1.1.4. In a map made with MapWorks, this works for all roads you built, also after an export.

---

[Back to Features and Functions](Features-and-Functions)
