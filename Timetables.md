# Timetables

Bus, tram and train lines of a map are drawn with the **line tool** and timed in the **timetable editor**. You can make a line, give it departures, rename and delete lines and trips, and see the result on the map. The vehicle groups that run the lines are edited in the **Vehicles** window.

Lines and timetables are edited on the base map of a project. A chrono variant shows them, but its timetable cannot be changed yet (see [Chrono Variants](Chrono-Variants)).

**On this page:** [The lines popup](#the-lines-popup) · [Making a line](#making-a-line) · [The timetable editor](#the-timetable-editor) · [Renaming and deleting](#renaming-and-deleting) · [Removing a stop from the stop list](#removing-a-stop-from-the-stop-list) · [Vehicles and depots](#vehicles-and-depots) · [Good to know](#good-to-know)

![The line tool with the stops of a bus line on the map](images/timetable-line.jpg)

---

## The lines popup

The **Lines** button of the bottom bar lists the lines of the map with their stops and trips. Click a line to highlight it on the map; click it again to show all lines alike. Two buttons lead on:

- **Edit timetable...** opens the timetable editor.
- **Vehicles...** opens the vehicle groups.

The **Routes** button of the view bar shows the bus stops and the lanes of the lines on the map; see [Viewing a Map](Viewing-a-Map#routes).

![The Lines popup with the lines of the map](images/timetable-lines.jpg)

---

## Making a line

Press **B** or choose the **Line** tool.

1. **Click the bus stops** in the order the bus serves them. The way over the map's roads shows at once.
2. Use the **Outbound** and **Return** modes to make the stops of each direction. **Copy reversed** takes the outbound stops in reverse as the return trip; other stops, one-way streets and other roads are possible on the way back.
3. A **ring line** ends where it begins and has no return: click the first stop again, or switch **Ring line** on.
4. Switch on **Waypoint mode** and click a road to make the bus pass it without a stop there.
5. Give the line a **name** and choose its **vehicle group**. The vehicle is a road vehicle (a bus) by default; a line on rails takes a group of trains or trams.
6. **Save line** writes the line, its trips, the station links and any new stops. The timetable editor opens next, for the departures.

The stop strip of the window shows the stops in order. Click a stop to select it, drag it to change the order, and press **Delete** to take it out; the left and right arrows move the selected stop as well. **Clear** removes all stops of one direction. The line is checked when it is saved, and the status line names what the check found.

A stop that is not yet in the map's stop list can be named by double-clicking its name in the strip.

---

## The timetable editor

The timetable editor changes when the trips of a line leave and how long they take. Nothing is written until you press **Apply**; **Cancel** closes it without changes. After Apply the lines on the map are read again.

![The timetable editor with the tours and the trips of a line](images/timetable-editor.jpg)

- **Tours** group the trips of a line that one vehicle drives. Add a tour with **+ Tour** and remove it, with all its trips, with **- Tour**. Give it a **tour name** and a **vehicle group**.
- **Runs on** sets the days of a tour: **Mon** to **Sun**, **Holidays**, **School term** and **School holidays**.
- **Shift tour** moves every trip of a tour by the minutes in **Shift by (min)**; negative values make it earlier.
- **Add trips every so often** adds a trip at an interval: choose the **trip** and its **profile**, then enter the first and the last departure as **From / to / every (min)** and press **Add trips**.
- The **Trips** list shows each trip with its departure, written as `H:MM` (also `H:MM:SS` or minutes after midnight), and its **profile**: the running time of the trip file that is used. The button on a trip removes it from its tour.
- **Running times** sets how long a trip takes from its first to its last stop, for each profile. The values apply to every tour that runs the trip.

When the timetable is applied, MapWorks writes the timetable files and reports how many were written. A value that cannot be read is named in the status line, for example `"10.30" is no time; use H:MM.`

---

## Renaming and deleting

The section **Rename and delete lines and trips** of the timetable editor works on the files of the map. Choose the line or trip file, type a **New name**, and press **Rename**; **Delete** removes the file.

- **Rename a line**: the line file is renamed. Not possible while a chrono variant switches the line off.
- **Rename a trip**: the trip file is renamed, and the tours that run it follow.
- **Delete a line**: the line file goes, with the trips that only this line runs and the tracks that only they drive. Not possible while a chrono variant switches the line off.
- **Delete a trip**: the trip file goes. A trip that a tour still runs cannot be deleted; remove it from the tour first.

Each of these is one undo step with **Ctrl+Z**.

---

## Removing a stop from the stop list

A bus stop is an object of the map, and the stop list of the map (`Busstops.cfg`) names it. Select the stop: the inspector shows whether it is in the stop list, and can add it there or **Remove from stop list**. Removing takes the stop out of the list and its station links; the object stays on the map. It is refused while trips still stop there; remove the stop from those trips first.

---

## Vehicles and depots

**Vehicles...** edits the vehicle groups of the map. A tour names a vehicle group, and random traffic can use one too.

- A **depot** lists the vehicle types of its buses, each with its fleet numbers and plates. **New depot** makes one with a name, a first vehicle type and the depot file of that bus. A depot with no vehicle type says that no bus would run for it.
- A **group** of vehicles without a depot is made with **New group**; it lists vehicles with a weight for random traffic.
- **Delete group** takes a group out of the file. It is not possible while a tour names it.

---

## Good to know

- Lines, trips and timetables follow openOMSI's source code. MapWorks checks what it writes, but openOMSI decides how the timetable runs; see [Limitations](Limitations).
- A chrono variant can switch lines off, but it cannot change the stops, connections and trips of its own timetable yet; see [Chrono Variants](Chrono-Variants).

---

[Back to Features and Functions](Features-and-Functions)
