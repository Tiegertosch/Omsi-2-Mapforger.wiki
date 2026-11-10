# Roads

Press **R** and build a road: click where it starts, click for each point, and MapWorks lays the road, fits the ground to it and builds junctions where it meets other roads. This page covers the road tool, its options, changing roads that exist and building dual roads.

![The road tool with its options and the road menu](images/roads-menu.jpg)

**On this page:** [Building a road](#building-a-road) · [Choosing a road](#choosing-a-road) · [Options](#options) · [Parallel roads](#parallel-roads) · [Changing roads](#changing-roads) · [Dual roads](#dual-roads)

You need a **project** to build roads ([Getting Started](Getting-Started)). Ctrl+Z takes back a whole road, with its junctions, in one step.

---

## Building a road

1. Press **R**. The *Options* panel and the road menu open next to the map.
2. **Click** to start the road, **click again** for each further point. The status line says what each click will do.
3. **Esc** ends the road. Clicking a free road end, or a junction's connection point, continues from there.

While you point, a preview shows the road before you click; it turns red where it cannot be built, with the reason in the status line.

![A road built across another: MapWorks cut both and made a crossroads](images/roads-built.jpg)

---

## Choosing a road

The road menu lists all road profiles (`.sli`) of your installation, with a picture of each, in tabs: *In map*, *Favorites*, *My roads* (your own road types), *One-way*, *2 lanes*, *3-4 lanes*, *5+ lanes*, *Median*, *Rail*, *Paths* and *Other*. **Search all roads...** finds a road by name; the star on a picture makes it a favourite. The **folder button** chooses which folders of *Splines* the menu reads; see [Objects](Objects#choosing-the-folders).

**New road type...** opens the road builder, where you make a road of your own; see [Road Types](Road-Types).

---

## Options

| Option | Choices |
|---|---|
| **Mode** | *Straight*: every click ends a straight piece; a turn off a straight road is rounded with the *Corner radius*. *Curved*: first a control point, then the end, as a smooth curve. *Free*: each piece bends on from the last. |
| **Snap** | *Roads* (free road ends and connection points), *90°* (right angles to the road you continue or a road nearby), *Guides* (lines in line with and square to nearby road ends). |
| **Height** | *Terrain* (follow the ground), *Smooth*, *Manual* with an *End height*; a warning above a set gradient (*Warn above (%)*). |
| **Piece length (m)** | How long the pieces are that the road is cut into. |
| **Fit terrain** | Shapes the ground to the new road. |
| **Make junctions** | Builds junctions where the road crosses or ends on other roads; see [Junctions](Junctions). |
| **Parallel** | Builds roads beside the road; see below. |

---

## Parallel roads

**Parallel** builds roads beside the road you draw, for example the second carriageway of a dual road. Choose *Left*, *Right* or *Both*, set the *Distance* in metres, and tick *Opposite way* to make the parallel road run the other way.

![A road with parallel roads on both sides, as a preview](images/roads-parallel.jpg)

Parallel roads also get crossroads of their own where they cross other roads. They are not yet built round a rounded corner into junctions, nor where the road ends on a road, junction or connection point; see [Limitations](Limitations).

---

## Changing roads

Select a road piece (a *spline*) and handles appear:

- Drag its **end** to move it, or its **middle handle** to bend it. Hold **Alt** to keep the joint free of kinks.
- The **inspector** sets the heights of both ends; their neighbours follow.
- **Cant and skew**: *Cant start* and *Cant end* are how much the road rises or falls across its width, in percent. Positive values lower the right side, as on a right-hand bend. A cant given at a joined end goes to the spline joined there too, so the road stays level across the joint. *Skew start* and *Skew end* (in tiles of version 14 and later) shift the cross-section along the spline, for mitred corners; only this spline changes. **Apply cant and skew** writes them, as one undo step. A road built with *Fit terrain* gets its ground fitted to the new cant at once (see [Terrain](Terrain#roads-stay-fitted)).
- **Texture and mirroring**: *Mirrored* turns the cross-section over, so paths, rows of objects and the profile lie on the other side of the centre line; keep it the same along a whole road. *Tex. offset* is how far along its chain the spline begins, in metres: the textures start there, and rows of objects count from it. Editing the road puts it back to where the chain puts it. **Apply texture and mirror** writes both.
- Roads of different widths that meet get a **transition piece** between them.
- **Delete spline** in the inspector removes the selected road piece.

In a [chrono variant](Chrono-Variants) you can build new roads, change the type of a piece and delete a piece for the days the variant applies; the base map stays as it is.

---

## Dual roads

A road with a narrow median is one spline: at junctions its median ends in an island, optionally with a left-turn lane; see [Junctions](Junctions) and [AI Traffic](AI-Traffic#left-turn-lanes).

For a wide median (about 20 m and more), build two one-way carriageways with **Parallel** and **Opposite way**. Each gets its own junctions, with a piece of the cross street in the median. They need about 30 to 35 m from carriageway middle to middle.

---

[Back to Features and Functions](Features-and-Functions)
