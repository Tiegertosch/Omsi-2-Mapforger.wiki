# Signal Routes

A signal route tells trains and trams which track a rail signal clears: the track pieces from the signal to the next signal, a distant signal that announces it and a speed limit. MapWorks reads the routes of your map from `signalroutes.cfg`, shows them on the map, lets you edit and delete them and creates new ones by searching the rails. **Switches** show their branches and the position a route needs.

Maps without rail signals do not need signal routes; the list then says so.

**On this page:** [The list](#the-list) · [Showing a route](#showing-a-route) · [Editing a route](#editing-a-route) · [Deleting a route](#deleting-a-route) · [Creating a route](#creating-a-route) · [Switches](#switches) · [Good to know](#good-to-know)

---

## The list

The **Signal routes** button of the bottom bar opens the list of every route of the map. Each route shows:

- its number, the signal it starts at (with the file of its object, or *not on the map*), and its aspect: **Proceed** or **Proceed at reduced speed**;
- how many track pieces it runs over; a switch counts once for each branch it uses;
- its speed limit in km/h, if it has one, and its **distant signal** and **next signal**.

A route with a finding has a yellow edge and shows its first finding in yellow; hover over it for all of them. Routes that you have changed are marked **edited**. Right-click a signal with a route on the map and choose **Signal routes...**: the list then shows only the routes of that signal, and a chip *Signal n* removes that limit again.

![The signal route list with route 20 selected](images/signal-routes-popup.png)

---

## Showing a route

Click a route in the list. The map moves to it and marks its track pieces in orange, its signal as a filled orange disc, its distant signal as a blue diamond and its next signal as a green square. A legend under the list explains the marks. The detail of the route then says how many of its track pieces were found on the map, for example *4 of 4 track pieces found on the map*. Click the route again to clear it.

While the list is open, every signal with a route carries a small ring.

---

## Editing a route

Select a route in the list. Its detail box has fields for the changes; they are only offered on a map you can edit (not in a chrono variant's view).

![Route 15 with its edit fields in the detail box](images/signal-routes-edit.png)

| Field | What it sets |
|---|---|
| **Kind** | The kind number of the route, a whole number from 0. |
| **Aspect** | **Proceed** or **Proceed at reduced speed**. |
| **Distant signal** | The ID of the signal that announces the route. Click the pipette and then a signal on the map to use its ID; **Remove** clears it. |
| **Next signal** | The ID of the signal that follows the route. Click the pipette and then a signal on the map; **Remove** clears it. |
| **Speed limit** | In km/h, above 0. Empty means no limit. |

Each change is written into `signalroutes.cfg` as soon as you make it, as one undo step; the status line says what changed. A signal that is not on the map is still shown with its ID, and a finding tells you so.

---

## Deleting a route

Press the red **Delete route** button and confirm in the question that follows. The route is taken out of `signalroutes.cfg`; its track pieces and signals stay on the map and can be deleted afterwards. **Ctrl+Z** brings the route back.

Track pieces and signals that a route uses cannot be deleted while the route exists. Moving, changing or deleting tiles keeps the routes in step: their path numbers and tile numbers follow the pieces, and deleting a tile keeps the signal aspects of its routes.

---

## Creating a route

A new route is planned in the **New route...** window, which you open from the list or with **New signal route...** in the right-click menu of a signal.

1. **Signal.** Click the signal of the new route on the map, or use the pipette. The route starts beside its track in the direction the signal faces.
2. **Ends at.** Choose the end of the route:
   - **Next signal**: the route ends at the next signal ahead that has a route of its own;
   - **Signal**: the route ends at the track beside a signal you pick on the map;
   - **Track piece**: the route ends with a piece of track you pick on the map.
3. **Start.** Where the route begins: **Automatic** does what OMSI's own routes do (at the signal's piece when the signal stands in its first half, else at the next piece), or **At the signal's piece** or **At the next piece**.
4. **Overlap.** How many track pieces the route runs on beyond the target signal, from 0 to 3, as a margin for trains that stop late. OMSI's own routes often run one piece on. The overlap does not apply to a chosen track piece.
5. **Ways.** MapWorks searches the rails and lists the ways it finds, the shortest first. Each way shows its length, its number of pieces, its overlap and where it ends. Click a way to show it on the map.
6. Set the **Aspect** (**Automatic** gives reduced speed with a speed limit and proceed without one), the **Distant signal**, the **Next signal** and the **Speed limit**. The distant and next signal are filled in when the map already has them for this signal or its end.
7. Press **Create route**. The route is written into `signalroutes.cfg`, and **Undo** takes it back.

![The plan of a new route with its list of ways](images/signal-routes-plan.png)

If no way is found, the window gives the reason. Typical causes are a gap in the track, a target behind the signal, or track that does not connect. A search that gives up on a very large network asks you to choose a nearer target. Finding the track needs the object and spline files of your OMSI installation; without them the window says so.

---

## Switches

A switch has a branch for each of its positions. MapWorks shows them in both the view from above and in 3D:

- **Select a switch** to see its branches and the position each one takes, numbered on the map. The inspector shows the number of positions of the switch.
- A **selected route** marks the switches it passes on the map with the position it needs, as **switch → n**.

![A selected switch with the numbers of its positions](images/signal-routes-switch.png)

![A route with its switch marks](images/signal-routes-marks.png)

The route does not set the switch: the trains set their switches themselves, as OMSI does. What a route needs is shown, so you can check that the track is laid for it. The map check reports switches and rail paths that cannot work; see [Checking a Map](Checking-a-Map#rail-paths-and-switches).

---

## Good to know

- **A map of your installation is never written.** Routes of such a map are read and shown; changes go into your project and are written when you export ([Saving and Exporting](Saving-and-Exporting)).
- The meaning of the **kind** number and of aspects above *Proceed at reduced speed* is not known yet; MapWorks keeps them unchanged.
- openOMSI's own switch and signal files are not read by MapWorks yet ([Limitations](Limitations)).

---

[Back to Features and Functions](Features-and-Functions)
