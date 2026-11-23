# Checking a Map

**View > Check map...** reads the whole loaded map and writes a report on it, topic by topic. Use it on a map you have just made or changed, or on a map from somebody else before you drive it.

![The map check report](images/check-report.png)

**On this page:** [Running the check](#running-the-check) · [The topics](#the-topics) · [Reading a finding](#reading-a-finding) · [Two topics with a button](#two-topics-with-a-button)

---

## Running the check

1. Open a map. Any map will do: reading it changes nothing.
2. Choose **View > Check map...**. A window lists the topics with a short result each, marked **OK**, as a note, or as a problem.
3. Press **Copy report** to put the whole report on the clipboard, for a message or a [bug report](Reporting-a-Bug). **Close** closes the window.

The check works on the map as it is now, including your changes in the project. It can take a moment on a large map.

---

## The topics

| Topic | What it says |
|---|---|
| **Import** | Whether all tiles were read without warnings, for example *All 19 tiles read without warnings.* |
| **Spline connections** | How many links between roads meet within half a metre, for example *38 of 38 links meet within 0.5 m.* |
| **IDs** | That every ID in the base tiles is used once. |
| **Entry points** | That every entry point lies on its object, for example *7 of 7 entry points lie on their object.* |
| **Attachments** | That attached objects and the rows along splines hang on parents and splines that exist. |
| **Variable parents** | That every variable parent exists. |
| **Object and spline files** | How many of the object and spline files the map uses are installed. |
| **Junctions** | The connection points of junction objects: how many are connected, how many *need review*, are *invalid* or are *free*. Free ones may be meant as open ends. |
| **Timetable** | The timetable's stops, station links, tracks, trips and lines, and whether every reference holds. A map without a timetable says so. |
| **Chrono variants** | Whether the variants are consistent (none ends before it starts, every change list names elements that exist), and what all of them together add, delete and change. |
| **Made objects** | The junctions and other objects MapWorks made for this project under `Sceneryobjects\Mapforge`, and whether any of them is no longer named by a map, an export or the undo history. |
| **Chain offsets** | Roads that store where their chain begins wrong, such as roads built by early versions. openOMSI counts rows from that value and runs textures on from it. |
| **DLC objects** | Which objects belong to a DLC; players without that DLC do not see them. Needs Steam's file lists. |

---

## Reading a finding

Each finding says what is wrong and **links to its tile**. Click the link and the map jumps there. Fix it, run the check again, and the topic turns green.

A **note** is something to look at, not a fault: a free connection point may be an open end you meant, and a DLC object is only a problem if you share the map with players who lack the DLC.

---

## Two topics with a button

- **Chain offsets**: *Store offsets* writes the right values and moves the rows along those roads with them, so they stay where they stand. It is one undo step.
- **Made objects**: *Delete unused* removes the folders of objects that nothing names any more, and frees their disk space. It only looks at this project's objects.

---

[Back to Features and Functions](Features-and-Functions)
