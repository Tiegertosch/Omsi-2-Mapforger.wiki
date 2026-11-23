# Road Types

The road type window makes a road of your own, or changes one that exists. You put it together from lanes, side by side, give each lane its width and surface, and save it. MapWorks writes it as an OMSI road profile, and it is chosen in the road tool, ready to build with.

![The road type window: a new road type, with its cross-section in lanes and walks](images/builder.jpg)

The window is modelled on Road Builder for Cities: Skylines II. It opens as a movable window with its own undo steps (Ctrl+Z); **Esc** closes it.

**On this page:** [Opening the builder](#opening-the-builder) · [Lanes](#lanes) · [Lines and surfaces](#lines-and-surfaces) · [Rows along a lane](#rows-along-a-lane) · [Saving](#saving) · [Changing a type](#changing-a-type) · [Starting from a road that exists](#starting-from-a-road-that-exists)

---

## Opening the builder

Choose **View > Road builder...** from the menu bar, or **New road type...** in the road menu of the road tool (R). The window opens with the **cross-section** of the road in the middle: a clickable drawing of its lanes. Click a lane to choose it; its properties are shown beside the drawing. To start from a template, pick one from the grid, which shows a preview of each.

To change a road type that exists, open its window from the road tool's menu; the title then reads *Edit* and the name of the type. The window shows which splines of the map use it before you save.

---

## Lanes

The bar shows the road in cross-section, with the width of each lane. Click a lane to pick it.

- **Add a lane right of the one picked**: *Driving lane*, *Sidewalk*, *Median*, *Shoulder*, *Bus lane*, *Bike lane*, *Parking lane* and *Tram lane* (on its own or shared with cars). Each has its own width.
- **Move left**, **Move right** and **Remove** change the picked lane. You can also drag lanes to reorder them.
- **Start from a template**: *2 lanes*, *4 lanes*, *2+2 with median*, *One-way*, *Bus lanes*, *Parking and bikes*, *Country road*, *Tram in the street*, *Tram in the middle* and *Footpath*.
- **Width** sets the picked lane's width in metres.

Driving lanes run in either direction; the arrows on them show which.

---

## Lines and surfaces

- **Lines**: the line between each two lanes is chosen as on German roads, or by you. Click the line between two lanes to change it. Edge lines are chosen the same way.
- **Surface**: each lane has its own surface; *Standard* to begin with, and *Choose...* picks another.

---

## Rows along a lane

A lane that is a sidewalk, median, shoulder or parking lane can carry **rows** of objects along it: trees, street lights or other objects, every so many metres, at the kerb, in the middle or at the far side, turned as needed. They are laid whenever the road is built. Pick the object with **Objects: Choose...**; *None* takes it away.

---

## Saving

- Type a **name** and press **Save**. The type is written as an OMSI road profile with kerbs, levels, AI lanes and markings.
- It appears under **My roads**, and the road tool uses it straight away.
- **Bus lanes** of your own types keep AI cars out by themselves.

---

## Changing a type

In the road menu, under *My roads*, the **pencil** on a type opens it again.

- **Save** changes it everywhere it is built, junctions and rows included, as one undo step.
- **Save as new type** keeps the old one and makes a new one.
- **Delete** removes a type that nothing uses.

---

## Starting from a road that exists

**From the chosen road** takes any road of your installation apart into its lanes. Use it as the starting point for a road of your own: change a lane, add a sidewalk, save under a new name.

---

[Back to Features and Functions](Features-and-Functions)
