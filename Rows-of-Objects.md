# Rows of Objects

Lamps along a street, trees beside a road, bollards at a kerb: press **T** and lay a **row** of objects along a road in one go, on one or both sides, every so many metres.

![A row of trees laid along a road on both sides](images/rows-laid.jpg)

**On this page:** [Laying a row](#laying-a-row) · [The options](#the-options) · [Changing or deleting a row](#changing-or-deleting-a-row) · [Rows from a road type](#rows-from-a-road-type)

You need a **project** ([Getting Started](Getting-Started)). Ctrl+Z takes a row back in one step.

---

## Laying a row

1. Press **T**. The Objects window opens in its *Rows* mode, with the object library.
2. Click an **object** in the library: the object the row is made of.
3. **Point at a road.** A preview shows where the objects would stand; the row lies on the side of the pointer.
4. **Click** to lay the row. By default a click lays it along the **whole road**, from junction or free end to junction or free end, evenly spaced. The status line says how many objects it laid.

With **Whole road** switched off, you click where the row starts and where it ends instead.

Rows count from the road's **chain offset**, as openOMSI does.

---

## The options

| Option | What it sets |
|---|---|
| **Every (m)** | The distance between the objects of a row along the road (25 m to begin with). |
| **From centre (m)** | The distance of the objects from the road's centre line. Empty puts them 0.5 m inside the edge of the road's profile, on the pavement. |
| **Height (m)** | The height of the objects above the road. |
| **Heading (°)** | The turn of each object against the road's direction. On the other side of the road the object faces the road the other way round. |
| **Both sides** | Lays a row on both sides of the road at once. |
| **Whole road** | A click lays the row along the whole road (switch off to click the start and the end). |
| **Follow slope** | The objects lie in the surface of the road: they tilt with its gradient and cant instead of standing upright. It suits parking spaces, surface markings and rails; posts and lamps stand better without. |

**R** turns the objects by 15°, **Shift+R** back.

---

## Changing or deleting a row

Click an object of a row to **select the row**. Then:

- change its values in the panel, **Follow slope** included, and press **Enter**, or
- choose another object in the library to **swap the object** of the whole row, or
- press **Del** to delete the row.

---

## Rows from a road type

A [road type of your own](Road-Types#rows-along-a-lane) can carry rows too: trees or lights along a sidewalk, median, shoulder or parking lane. They are laid whenever the road is built, so you do not lay them by hand.

---

[Back to Features and Functions](Features-and-Functions)
