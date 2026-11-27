# Checking a Map

**View > Check map...** reads the whole loaded map and writes a report on it, topic by topic. Use it on a map you have just made or changed, or on a map from somebody else before you drive it.

![The map check report](images/check-report.png)

**On this page:** [Running the check](#running-the-check) · [The topics](#the-topics) · [Rail paths and switches](#rail-paths-and-switches) · [Reading a finding](#reading-a-finding) · [Two topics with a button](#two-topics-with-a-button)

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
| **Signal routes** | Whether every route of `signalroutes.cfg` names signals and track that exist on the map, and whether its track pieces run where the rails are, for example *2 signal routes over 5 track pieces; all match the map.* Without the OMSI installation the paths of the track pieces are not checked. A map without routes says so. |
| **Rail paths and switches** | The rail paths of the map, the switch types and the findings on the track: open rail ends, switches and branches that do not work. See [Rail paths and switches](#rail-paths-and-switches). |
| **Made objects** | The junctions and other objects MapWorks made for this project under `Sceneryobjects\Mapforge`, and whether any of them is no longer named by a map, an export or the undo history. |
| **Chain offsets** | Roads that store where their chain begins wrong, such as roads built by early versions. openOMSI counts rows from that value and runs textures on from it. |
| **DLC objects** | Which objects belong to a DLC; players without that DLC do not see them. Needs Steam's file lists. |

---

## Rail paths and switches

The rail topic reads the rail paths of the map and its switches, and checks them against the signal routes. Each finding names the element and the tile, and most name the route they affect. A finding is a **warning** or an **error**; the summary counts both.

![The rail paths and switches topic in the map check, Berlin-Spandau](images/check-rail-paths.png)

| Finding | What it means | What to do |
|---|---|---|
| A rail path ends without track going on, and a signal route runs over it. No other rail end lies within 10 m. | The route runs into the end of the track: a missing piece, or the real end of the line. | Check the end. If track should continue, lay the missing piece; if the line really ends here, shorten or delete the route. |
| A rail path ends without track going on, and another rail end lies within reach but too far to join. | There is a gap of a few metres in the track. | Move one of the two ends so they meet, or lay a piece of track between them. |
| A switch has path ends that no track joins. | One or more branches of the switch lead nowhere. | Connect the branch to its track, or check whether the switch is placed where its track is. |
| A signal route runs over a switch in two positions at once. | The route needs both branches of the switch, which a train cannot take together. | Delete the route or create it again with one way, as described in [Signal Routes](Signal-Routes#creating-a-route). |
| The track branches without a switch. | Track goes on in two directions at a point without a switch object. openOMSI cannot set which way a train takes. | Place a switch at the branch, joined to the track. |
| A switch gives a different number of positions than its paths use, or its number of positions is not readable. | The switch object's data does not match its paths, so openOMSI may not be able to set every branch. | This is in the switch object's file, which MapWorks does not change. Use a switch object whose data matches its paths. |
| A switch direction comes before the first path and belongs to no path. | Data at the start of a switch object's file. | As above: use a switch object whose data is complete. |

Routes and switches are read from the map as it is now, including your changes in the project. Fix a finding, run the check again, and the topic turns green. Click the link of a finding to go to its tile.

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
