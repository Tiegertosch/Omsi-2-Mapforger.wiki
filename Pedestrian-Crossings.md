# Pedestrian Crossings

A pedestrian crossing lets people walk across a road. MapWorks makes them in three places: on an arm of a junction, as a piece cut into a road, and as the zebra marking on the road. A crossing can get its own lights from the [traffic light editor](Traffic-Lights).

**On this page:** [A crossing on a junction arm](#a-crossing-on-a-junction-arm) · [A crossing in a road](#a-crossing-in-a-road) · [The zebra marking](#the-zebra-marking) · [Good to know](#good-to-know)

---

## A crossing on a junction arm

Use it at a junction made in your project.

1. Press **L** or choose the **Lanes** tool, and click the junction.
2. Open the **Crossings** tab. It lists every arm of the junction.
3. Set the **Distance from corner** (how far out along the arm the centre of the crossing lies, measured from where the corner of the junction starts) and the **Width** of the crossing in the tile next to the arm.
4. Click the arm, or its **Add crossing on arm** button, to lay the crossing there.

The crossing lays a footpath across the arm and cuts the pavement paths where they meet it, so people can change the side of the street. The arm reaches out further to make room for it, and the road joined to it is cut back.

![The Crossings tab with a crossing on the first arm](images/pedestrian-crossing.jpg)

To change a crossing, set the distance and width in the tile and press **Set the values for arm**. To take it away, press **Remove crossing from arm**; the arm gets its usual length again. The status line says when a crossing cannot be made, and why.

---

## A crossing in a road

A crossing can also be cut into a road between two junctions.

1. Press **R** for the road tool.
2. Switch **Insert crossing** on in the tool's options.
3. Click on the carriageway of the road where the crossing should be. The status line names the road piece it puts the crossing into.

Switch **Insert crossing** off to build roads again. A chrono variant cannot have a crossing piece cut into its roads.

---

## The zebra marking

A **zebra crossing** is a marking of the [markings tool](Road-Markings). Its bars are 0.5 m wide and 0.5 m apart, and the marking is 4 m long. Drawn across an arm, it lies in the arm behind the stop line, as sign 293 has it. Choose the style **Zebra crossing** in the markings tool.

![A zebra crossing across an arm, with stop lines](images/pedestrian-zebra.jpg)

---

## Good to know

- The lights of a crossing are set in the [traffic light editor](Traffic-Lights). The assistant gives a light to each footpath over an arm when **Crossings get a light of their own** is on, which it is by default.
- Footpaths are not vehicle movements: they have no signal group of their own unless the assistant gives them one.

---

[Back to Features and Functions](Features-and-Functions)
