# Timetables

Bus, tram and train lines of a map are drawn by the **line tool** and timed in the **timetable editor**. Both are in MapWorks now: you can make a line, give it departures, rename and delete lines and trips, and see the result on the map. The vehicle groups that run the lines are edited in the **Vehicles** window.

**On this page:** [The lines popup](#the-lines-popup) · [Making a line](#making-a-line) · [The timetable editor](#the-timetable-editor) · [Renaming and deleting](#renaming-and-deleting) · [Vehicles and depots](#vehicles-and-depots) · [Good to know](#good-to-know)

---

## The lines popup

The **Lines** button of the bottom bar lists the lines of the map with their stops and trips. Click a line to highlight it on the map; click again to show all lines alike. Two buttons lead on:

- **Edit timetable...** opens the timetable editor. If the map has no line yet, it makes the first one.
- **Vehicles...** opens the vehicle groups.

The **Routes** button of the view bar shows the bus stops and the lanes of the lines on the map.

---

## Making a line

Press **B** or choose the **Line** tool.

1. **Click the bus stops** in the order the bus serves them. The way over the map's roads shows at once.
2. Use the **outbound** and **return** modes to make the stops of each direction. The return trip can be copied from the outbound trip in reverse; other stops, one-way streets and other roads are possible.
3. A **ring** line ends where it begins and has no return: click the first stop again, or switch *ring* on.
4. Click a road to make the bus pass it without a stop there (a waypoint).
5. Give the line a **name** and choose its **vehicle group**. For a line on rails, a group of trains or trams is chosen.
6. **Save** writes the line, its trips, the station links and any new stops. The timetable editor opens next, for the departures.

The stop strip of the window shows the stops in order: click one to select it, drag it to change the order, and press **Delete** to take it out. **Clear** removes all stops of one direction. The timetable files are checked right after saving, and the status line names what the check found.

Bus stops are named on the object itself; a stop that no line uses can be removed from the list of stops, and the object stays on the map.

---

## The timetable editor

The timetable editor changes when the trips of a line leave and how long they take. Nothing is written until you press **Apply**; **Cancel** closes it without changes.

- **Tours** group the trips of a line that one vehicle drives. Add a tour with **+ Tour** and remove it with **- Tour**. Give it a name and a **vehicle group**.
- **Runs on** sets the days of a tour: Mon to Sun, **Holidays**, **School term** and **School holidays**.
- **Shift tour** moves every trip of a tour by the minutes you enter; negative values make it earlier.
- **Add trips every so often** adds trips at an interval: choose the trip and the profile, then enter the first and the last departure and the minutes between them.
- Each trip in the **Trips** list has its departure as `H:MM` (or minutes after midnight) and its **profile**, the running time of the trip file that is used. A trip can be removed from its tour.
- **Running times** sets how long a trip takes from its first to its last stop, for each profile. The values apply to every tour that runs the trip.

When the timetable is applied, MapWorks writes the timetable files and reports how many were written. An error names the value that cannot be read, for example `"10.30" is no time; use H:MM`.

---

## Renaming and deleting

Lines and trips are files of the map, and the timetable editor manages them:

- **Rename** a line: the line file is renamed. 
- **Rename** a trip: the trip file is renamed and the tours that run it follow.
- **Delete** a line: the line file goes, with the trips only this line runs and the tracks only they drive.
- **Delete** a trip: the trip file goes. A trip that a tour still runs cannot be deleted; remove it from the tour first.

Each of these is one undo step with **Ctrl+Z**.

---

## Vehicles and depots

**Vehicles...** edits the vehicle groups of the map. A tour names a vehicle group. A **depot** lists the vehicle types of its buses with their fleet numbers and plates; **New depot** makes one with a name, a first vehicle type and the depot file of that bus. A group of vehicles for tours can be made without a depot.

---

## Good to know

- Lines, trips and timetables follow openOMSI's source code. MapWorks checks what it writes, but openOMSI decides how the timetable runs; see [Limitations](Limitations).
- A chrono variant can switch lines off, but it cannot change the stops, connections and trips of its own timetable yet; see [Chrono Variants](Chrono-Variants).

---

[Back to Features and Functions](Features-and-Functions)
