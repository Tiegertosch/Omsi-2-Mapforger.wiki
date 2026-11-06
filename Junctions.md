# Junctions

When a road crosses or meets another road, MapWorks builds the junction for you: a crossroads where roads cross, a T junction where one ends on another. This page covers what a junction is, how to work on one, and the dual-road junctions with islands and left-turn lanes.

![A crossroads that MapWorks made, selected, with its connection points](images/junction-top.jpg)

**On this page:** [What you get](#what-you-get) · [Selecting a junction](#selecting-a-junction) · [Turning an arm](#turning-an-arm) · [Medians and islands](#medians-and-islands) · [Test junctions](#test-junctions) · [What else belongs to a junction](#what-else-belongs-to-a-junction)

---

## What you get

With **Make junctions** ticked in the road tool ([Roads](Roads)), a road that crosses another gets a **crossroads**, and a road that ends on another gets a **T junction**. The junction is an **object MapWorks makes for you**, with:

- a carriageway,
- rounded kerbs and pavements,
- **AI paths** for every way through,
- the right of way, set from the main road ([AI Traffic](AI-Traffic#right-of-way-priority)).

The roads are cut and joined to it. Ctrl+Z takes the whole thing back in one step.

![The same junction in 3D](images/junction-3d.jpg)

---

## Selecting a junction

Click it. The inspector names it and lists its **connection points** and which road each is joined to. A selected junction shows a red outline and its connection points as dots.

A junction made in MapWorks can then be worked on with the tools that need one: [Markings](Road-Markings) (**M**), [Lanes](AI-Traffic#lane-connections-lanes) (**L**), [Priority](AI-Traffic#right-of-way-priority) (**V**).

---

## Turning an arm

Select a junction made in MapWorks and **drag the handle on an arm** to turn it. The roads follow.

---

## Medians and islands

On a road with a median, the median ends at the junction as a **raised island** with a rounded nose and kerb. On a road with a median joined from one side only, the median and the far carriageway run straight through.

![A dual road crossed by a street: the median ends in an island](images/junction-island.jpg)

Where the median is wide enough, an arm can also get a **left-turn lane**: see [AI Traffic](AI-Traffic#left-turn-lanes).

---

## Test junctions

**Edit > Create test junction / T junction / crossroads from road profile** makes a junction of one road profile that you can place anywhere. It is useful to try a road type out.

---

## What else belongs to a junction

- **Markings**: [Road Markings](Road-Markings) draws lines, areas and arrows on a junction.
- **Lane connections**: the ways through a junction can be changed with the lanes tool; see [AI Traffic](AI-Traffic#lane-connections-lanes).
- **Right of way**: the main road has it automatically; change it with the priority tool.
- **The check**: [Checking a Map](Checking-a-Map) reports junction connection points that are invalid, to review, or free.

---

[Back to Features and Functions](Features-and-Functions)
