# Traffic Lights

The **Signals** tool (key **A**) shows and edits the traffic lights of a crossing: which signal group switches which movement, how long each phase lasts, whether the groups conflict, and what the program looks like on a clock. It works on every crossing of the map. You can change the lights of a crossing that **you made in your project** (with the [markings tool](Road-Markings), the [lanes tool](AI-Traffic#lane-connections-lanes) or the [road tool](Roads)). Crossings that come with OMSI open read-only: you see their program and can play it in the preview, but not change it.

**On this page:** [Showing a crossing](#showing-a-crossing) · [The four areas](#the-four-areas) · [Signal groups](#signal-groups) · [Phases and times](#phases-and-times) · [The timeline](#the-timeline) · [The preview clock](#the-preview-clock) · [Check and conflict matrix](#check-and-conflict-matrix) · [The assistant](#the-assistant) · [Templates](#templates) · [Signal heads](#signal-heads) · [Good to know](#good-to-know)

![The traffic light window over a crossing made in the project](images/signals-groups.jpg)

---

## Showing a crossing

1. Press **A** or choose the **Signals** tool.
2. Click a crossing in the map. The status line names it, with its number of approaches, movements and signal groups.
3. The approaches, lanes and movements of the crossing are drawn in the colours of their signal groups.

You can also right-click a crossing and choose **Traffic lights...**. For a crossing that comes with OMSI the entry reads **Traffic lights (read only)...**, and the window opens read-only. Right-clicking a signal head offers **Edit traffic lights...**.

The window is free: drag it over the map and keep the crossing in view. Its title bar collapses the window; **Esc** or the cross closes the tool and returns to the drag tool.

A crossing with no signal groups yet opens with the offer of the **assistant**.

---

## The four areas

The window has four areas along the top:

| Area | What it is for |
|---|---|
| **Signal groups** | Which light each movement obeys, the group names, and the signal heads |
| **Phases & times** | The program as **Phases** (which groups go together, and for how long) or as a **Timeline** |
| **Check** | Errors, warnings and hints, and the **conflict matrix** |
| **Assistant** | The **Proposal** of the assistant and the **Templates** |

The **preview clock** is in every area; see [The preview clock](#the-preview-clock).

---

## Signal groups

A **signal group** is one light of the crossing's program. All movements that obey the same group switch together.

- **Add group** creates a new group. It is red for the whole cycle until you paint it otherwise.
- **Rename** a group by typing a new name in its field.
- **Remove** a group with its trash button. If movements obey it, the first click asks you to click again. A group that signal heads in the map still show cannot be removed; move those heads to another group first.
- To give a movement a group, open the **Movements** list and choose the group in the movement's dropdown. **No signal** takes the movement off its signal. Clicking a movement selects it, so it lights up on the map.
- Clicking a group's row (not its name field) selects that group; its movements light up in the list and on the map.

A lane that several movements share stops at the same line and switches together; the window says so.

Changes to groups and to the movements are written at once, and **Ctrl+Z** takes them back. Only the timeline and the phases wait for **Apply** (see below).

---

## Phases and times

![The phases of a crossing with their times, and the timeline below](images/signals-phases.jpg)

A **phase** is a set of groups that go together. Each phase has its own times in seconds:

- **Green (s)**
- **Red-yellow (s)**, before the green
- **Yellow (s)**, after the green
- **All red (s)**, the clearance time between two phases

Click a group in a phase to let it go in that phase, or click again to make it wait. **Add phase** adds a phase at the end for the groups that no phase has yet. The arrows move a phase up or down by one, and the cross removes it.

The times are the same for every group in the phases view. Every phase needs green time, and two phases in a row may not let the same groups go. A program that changes times for single groups cannot be shown as phases; the window says so and offers **Open timeline**, where it can be edited.

**Apply** writes the phases, **Discard** forgets them. Nothing of the phases or the timeline is written before you press Apply, and Apply writes it as one step that **Ctrl+Z** takes back.

---

## The timeline

![The timeline: one row per group, with the preview bar under it](images/signals-timeline.jpg)

The timeline shows one row per signal group over the **cycle length** in seconds. Each row is drawn in the colour the group shows at that second.

- **Cycle length** sets how long the program lasts; every group starts again after it.
- **Paint with** chooses the colour: red, red and yellow, green, green and yellow, yellow or dark. A pedestrian light shows only red and green.
- **Drag along a row** to paint that stretch of time. Drag the edge between two stretches to move it; with **Shift** the step is a tenth of a second.
- Click a stretch to select it. **Start** and **Length** set its place exactly.
- **Split** cuts the selected stretch where you clicked it (or in its middle) and paints the part after the cut in the chosen colour.
- **Repeat** copies the selected stretch straight after itself; what follows moves on.
- **Remove** takes the selected stretch away; the one before it takes its time.
- **Apply** writes the changed timeline into the crossing as one step. **Discard** forgets the changes since the last Apply.

---

## The preview clock

The preview runs the program on a clock, as openOMSI runs it, so you can see how the crossing works before you drive it. It changes no file.

- **Play** and **Pause**, **Restart**, and one second back or forward.
- **Second** shows the second of the cycle; type one, or drag the bar, to jump there.
- **Speed** sets how fast the clock runs.
- **Loop** repeats the cycle; off, the preview stops after one cycle.
- **Request** appears where a group waits for a request point: pressing it asks for that group, as a pedestrian button would. Stop and jump points act as they do in openOMSI.

The preview bar sits under the timeline, and the timeline shows the state of every group at the current second.

---

## Check and conflict matrix

![The check area: the summary, the findings and the conflict matrix](images/signals-check.jpg)

The **Check** area lists the findings of the timing as **Error**, **Warning** or **Hint**. Each names the groups and the second. Examples: a group that goes from green straight to red without yellow, a pedestrian light that shows yellow, a head that shows a group the program does not have, or two groups that are green together while their paths cross. A finding has a link to the place where it is mended.

The **conflict matrix** compares the groups with each other. Each cell has one of four colours:

| Cell | Meaning |
|---|---|
| **Compatible** | The two groups may go together |
| **Conditionally compatible** | They may go together only if the turning traffic gives way |
| **Incompatible** | Their movements conflict: they must not be green together |
| **Not checked** | One of the groups has no movements to compare |

Click an **Incompatible** cell to allow the two groups to go together anyway. This is a **manual exception**: it is your decision, not something the check has proved safe. The check then names the cell as allowed by your exception, and the summary counts the exceptions. Click the cell again to take the exception back. Exceptions are kept in the crossing's file, and survive a new build of the crossing.

Without a finding the window says that the timing is clean. **Not checked** does not mean that there are no conflicts.

---

## The assistant

![The assistant proposal for a four-arm crossing](images/signals-assistant.jpg)

The **assistant** proposes a complete start for a crossing made in your project. Open it from the Assistant area (or from the offer shown on a crossing without groups). It analyses the approaches, lanes and movements of the crossing and shows what it finds:

- **Signal groups** for the movements, drawn in colour on the map;
- a **basic program** with a phase for each group, and the times you set in **Green (s)** and **Left-turn green (s)**;
- **Left-turn lanes get a phase of their own**: on, left turns from lanes of their own go in a phase of their own and need not give way; off, they go with the straight traffic and give way to oncoming vehicles;
- **Crossings get a light of their own**: on, each footpath that crosses an arm of the road gets a light, shown green in the phases where no vehicle crosses it, while turning vehicles give way; off, footpaths get no light;
- **heads** on the masts, one for each group at every approach it serves (**Place signal heads**);
- a report whether the proposal is **conflict-free**: no movements that cross or join without giving way go at the same time. Turning movements that give way are counted.

Nothing is changed until you press **Use proposal**; **Back** closes the assistant without changing anything. If the crossing already has groups, the first click on **Use proposal** asks you to click again, because it replaces them. Use proposal writes the groups, the program and the heads as one step, so **Ctrl+Z** takes it back.

---

## Templates

![The templates: built-in and your own, with the fit of the template to the crossing](images/signals-templates.jpg)

A **template** keeps a program so you can use it on another crossing, on any map. Each group is described by its arm, its direction and its lane type, not by object IDs. The Templates sub-area has two parts.

**Built-in** templates:

- **Two phases**: arms 1 and 3 go together, then arms 2 and 4; left turns go with the rest and give way. For a crossroads.
- **Four arms, one phase each**: every arm has a phase of its own, one after the other.
- **T junction**: every arm of three has a phase of its own.
- **Separate left turns**: arms 1 and 3 go, then their left turns from lanes of their own, then arms 2 and 4 and their left turns.
- **Crossing on request**: two arms; green until someone asks, then yellow, red for people to cross, and green again. Footpaths cannot be bound to a light.

**Your templates** are kept as files in `Documents\OMSI MapWorks\Signal templates`. **Save as template** keeps the groups, the times and what each group controls under the name you type. A name that exists is replaced only after a second click. **Delete** removes a template file (the crossings that used it are not touched).

Before a template is applied, the window checks how it fits the crossing: missing arms, movements without a group, groups without movements, and movements that two groups claim. Movements that do not fit can be given a group before applying, or left without one after a second click. **Apply template** writes the groups, the program and the bindings as one step; **Ctrl+Z** takes it back. Heads are not changed by a template; tick **Place heads for groups without** to place the missing ones with the head type, height and mast of the assistant.

---

## Signal heads

openOMSI runs a program only when the crossing has **heads**: the light objects that show the groups. The assistant places them at the stop line of each approach, with the crossing as their variable parent. You can also place heads yourself:

- choose the **head type**: an object of your installation with `[trafficlight]`; heads already used in the map come first;
- set the **height** above the junction. A head is only the light: the **mast** under it is an object of its own, which you choose as well;
- give the head its **group** in the **Signal heads** list of the Signal groups area. Only the head in the map changes, so this works at OMSI's own crossings too.

The list **Signal heads** shows the heads that name the crossing. **Place heads for groups without** adds a head for every group that has none yet. A group without a head is reported in the check, because openOMSI would show its traffic nothing.

---

## Good to know

- The program is written into the same files as before: nothing the editor does not show is lost.
- Changes are checked against the crossing. If a crossing is made again (for example with the markings tool), its signals must be made again too; the window says so.
- A map is read again when you open another map or view. Changes that were not applied are then discarded, and the window tells you.
- Timetables and traffic lights follow openOMSI's source code. MapWorks checks them, but openOMSI has the last word; see [Limitations](Limitations).

---

[Back to Features and Functions](Features-and-Functions)
