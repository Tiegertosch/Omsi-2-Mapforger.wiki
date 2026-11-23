# Traffic Lights

The **Signals** tool (key **A**) shows and edits the traffic lights of a crossing: which signal group switches which movement, and when each group shows red, yellow or green. It works on every crossing of the map. Crossings made in your project can be changed; crossings that come with OMSI are shown as OMSI has them.

**On this page:** [Showing a crossing](#showing-a-crossing) · [Signal groups](#signal-groups) · [The timeline](#the-timeline) · [Phases](#phases) · [Checks](#checks) · [The assistant](#the-assistant) · [Signal heads](#signal-heads) · [Good to know](#good-to-know)

---

## Showing a crossing

1. Press **A** or choose the **Signals** tool.
2. Click a crossing in the map. The status line names it, with its number of approaches, movements and signal groups.
3. The approaches, lanes and movements of the crossing are drawn in the colours of their signal groups.

On a crossing made in your project you can also right-click it and choose **Traffic lights...**. Crossings that come with OMSI open in **Traffic lights (read only)**.

The editor is a free window: you can move it over the map and keep the crossing in view.

---

## Signal groups

A **signal group** is one light of the crossing's program. All movements that share a group switch together.

- **Add group** creates a new group, red for the whole cycle. Then give the movements of the crossing this group in the list on the right.
- **Rename** a group with its number field. The heads of the group name it in their first label.
- **Remove** a group with its cross. A group that still has signal heads cannot be removed until the heads move to another group.
- Click a movement, or a lane in the list, and choose its group. **none** takes the movement off its signal.

A lane that several movements share stops at the same line and switches together; the editor says so.

---

## The timeline

The timeline shows one row per signal group over the **cycle length** in seconds. Each group is drawn in the colour it shows at that second.

- **Cycle length** sets how long the program lasts; every group starts again after it.
- **Paint with** chooses the colour: red, red and yellow, green, green and yellow, yellow or dark. A pedestrian light shows only red and green.
- **Drag along a row** to paint that stretch of time. Drag the edge between two stretches to move it; with **Shift** the change is in tenths of a second.
- **Split** cuts the selected stretch where you clicked it and paints the part after the cut.
- **Repeat** copies the selected stretch straight after itself; what follows moves on.
- **Remove** takes the selected stretch away; the one before it takes its time.
- **Apply** writes the changed timeline into the crossing as one step that **Ctrl+Z** takes back. **Discard** forgets the changes since the last Apply.

Nothing is written until you press **Apply**.

---

## Phases

A **phase** is a set of groups that go together. Each phase has its times: **Green (s)**, **Red-yellow (s)**, **Yellow (s)** and **All red (s)**. Click a group in a phase to let it go in that phase or wait. **Add phase** adds a phase at the end for the groups no phase has yet; the arrow moves a phase up by one, and the cross removes it. Every phase needs green time, and two phases in a row may not let the same groups go.

---

## Checks

The editor checks the timing and lists its findings as **Error**, **Warning** or **Hint**. They name the group and the second, for example a group that goes from green straight to red without yellow, or one that is for pedestrians and shows yellow. A finding that concerns two movements says that they are green together while their paths cross. A timing without findings says so.

The **preview** plays the program on a clock, so you can see how the crossing runs before you drive it.

---

## The assistant

The **assistant** proposes a complete start for a crossing made in your project:

- **signal groups** for the movements of the crossing;
- a **basic program** that gives each phase its time;
- an option to separate left turns from lanes of their own, which then go in a phase of their own and need not give way; off, they go with the straight traffic and give way to oncoming vehicles;
- **heads** on the masts, one for each group at every approach it serves (**Place signal heads**).

Nothing is changed until you press **Use proposal**; **Back** closes the assistant without changing anything. The first click on **Use proposal** asks you to click again, because it replaces the groups of the crossing. The proposal writes the groups, the program and the heads as one step, so **Ctrl+Z** takes it back.

The assistant also reports whether the proposal is **conflict-free**: no movements that cross or join without giving way go at the same time. Footpaths that cross lanes get no lights from the assistant, and the report counts them.



---

## Signal heads

openOMSI runs a program only when the crossing has **heads**: the light objects that show the groups. The assistant places them at the stop line of each approach, with the crossing as their variable parent. You can also place heads yourself:

- choose the **head type** (an object of your installation with `[trafficlight]`; heads already used in the map come first);
- set the **height** above the junction. A head is only the light: put a pole or a mast of your own under it;
- give the head its **group**. Only the head in the map changes, so this works at OMSI's own crossings too.

The list **Signal heads** shows the heads that name the crossing. **Place heads for groups without** adds a head for every group that has none yet.

---

## Good to know

- The program is written in the same files as before: nothing that the editor does not show is lost.
- Changes are checked against the crossing: if a crossing was made again (for example with the markings tool) its signals must be made again too; the editor says so.
- Timetables and traffic lights follow openOMSI's source code; they are checked in MapWorks, and openOMSI has the last word. See [Limitations](Limitations).

---

[Back to Features and Functions](Features-and-Functions)
