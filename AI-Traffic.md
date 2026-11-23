# AI Traffic

AI cars, buses, trucks and pedestrians follow **paths** that come with roads and objects. MapWorks shows them, finds the ones that lead nowhere, and lets you set the right of way, which lanes connect, and the rules on them. The tools are modelled on the mod *Traffic*.

![The AI paths of a crossroads: roads, footpaths and their direction](images/ai-paths.jpg)

**On this page:** [Paths](#paths) · [Right of way (Priority)](#right-of-way-priority) · [Lane connections (Lanes)](#lane-connections-lanes) · [Left-turn lanes](#left-turn-lanes) · [Traffic rules tool](#traffic-rules-tool) · [Traffic rules](#traffic-rules)

---

## Paths

**Paths** in the view bar shows the AI paths of roads and objects. Roads, footpaths and tracks have their own colours, with arrows for the direction and a wider line for the right of way.

- Path ends that nothing joins are **red**.
- The **Paths** tab of the [project browser](Project-Browser-and-Inspector) lists the roads, footpaths and rail and how many of each have an open end. **Next open end** jumps to the next one.
- Click a path: the inspector shows its element, the path and its rules.

---

## Right of way (Priority)

Press **V** on any junction object. A sign on each arm switches, with a click, between three states:

| State | Meaning |
|---|---|
| **Main road** | priority 192: this arm has the right of way |
| **Normal** | no rule |
| **Give way** | priority 64: this arm gives way |

**All arms normal** clears them. Junctions made in MapWorks give their main road the right of way by themselves.

![The priority tool on a crossroads: a sign on each arm](images/ai-priority.jpg)

---

## Lane connections (Lanes)

Press **L** on a junction made in MapWorks. **Dots** are the lanes leading in, **rings** the lanes leading out. Click a lane in, then a lane out, to add or take away the way between them, for example for turning lanes.

![The lanes tool: every way through a crossroads](images/ai-lanes.jpg)

| Button | What it does |
|---|---|
| **Every way through** | restores all ways |
| **No ways through** | removes them all |

The panel lists the ways in text (for example `0.1>2.1`: arm 0, lane 1 to arm 2, lane 1). **Auto markings** in the [markings tool](Road-Markings#auto-markings) paints the arrows these ways need.

---

## Left-turn lanes

In the lanes tool, under **Left-turn lanes**, each arm with a raised median at least 3 m wide can get a left-turn lane.

![A junction on a dual road with a left-turn lane on one arm](images/ai-leftturn.jpg)

- **Taper (m)** and **Storage (m)** set how long the median takes to give way and how long the lane runs at full width. They start at 20 m and 30 m.
- **Add on arm n**, **Remove from arm n** and **Lengths above for arm n** change it, each as one undo step.

The arm then reaches further out: the road is cut back to make room. A narrow island with a kerb stays beside the lane and leads back to the full median over the taper. The lane gets a lane boundary, a broken broad line along the taper and two left arrows.

![The left-turn lane in 3D, with its markings](images/ai-leftturn-3d.jpg)

AI traffic turning left leaves the lane next to the median at the start of the taper. Only the turn lane turns left; the other lanes go straight on or right.

---

## Traffic rules tool

Press **V** or choose the **Traffic rules** tool. Pick a sign in its options, then click or drag it onto the map:

- **Onto a junction arm**: *Priority road* (StVO 306: the arm's paths straight on and to the right go first), *Yield* (StVO 205: every path of the arm lets the others go first) or *Normal*, which takes a sign off the arm.
- **Onto a road piece**: a **speed limit** (StVO 274, in km/h, for vehicles on every lane), or an **overtaking ban** (StVO 276). **Clear** takes the speed limit or the ban off the piece; the other rules stay.
- **Scope**: *This piece* puts the rule on the road piece under the pointer. *Whole road* puts it on every piece of the road you point at, from junction to junction or to a free end.
- **Custom speed** uses the speed typed in the options.

The button *Clear junction* takes the right-of-way rules off every arm of a junction, as one undo step. Esc closes the tool's window.

---

## Traffic rules

With **Paths** on, select a road or a junction. **Traffic rules** in the inspector sets, for all lanes or for the ones you click:

- a **speed limit** (km/h),
- the amount of **traffic**: default, none, low, half, high,
- whether **AI cars**, **AI buses** and **AI trucks** may use them,
- **No overtaking** (on road lanes): nobody drives over to the oncoming half of the road to pass there, as with a solid centre line.

The numbers 0, 1, 2, ... are the lanes; **All** is every lane, and you can click single lanes instead. The button at the bottom (*Apply to 20 lanes*) writes the rules. **Ctrl+click** on the map adds more road pieces to the selection; **Whole road** takes every piece between two junctions. Bus lanes of your own road types keep AI cars out by themselves ([Road Types](Road-Types)).

In a [chrono variant](Chrono-Variants) the rules and the right of way are written into the variant instead of the base map.

![Traffic rules in the inspector](images/ai-rules.png)

---

[Back to Features and Functions](Features-and-Functions)
