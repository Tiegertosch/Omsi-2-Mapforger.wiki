# Limitations

MapWorks is under active development. This page lists what it cannot do yet, so that you do not look for it.

**On this page:** [Not yet](#not-yet) · [Good to know](#good-to-know)

---

## Not yet

- **Timetables** can be inspected but not edited. The *Routes* view shows them, and the [map check](Checking-a-Map) reads them.
- **Chrono variants** take objects, their types and labels, traffic rules, right of way, road types, new roads and the lines they switch off. Junctions, lane connections, terrain and the stops, connections and trips of a variant's timetable cannot be edited yet. New roads in a variant stand alone, without junctions or parallel roads. See [Chrono Variants](Chrono-Variants).
- **Parallel roads** are not yet built round a rounded corner into junctions, nor where the road ends on a road, junction or connection point. See [Roads](Roads#parallel-roads).
- **Two carriageways with their own junctions** need about 30–35 m from carriageway middle to middle. Narrower medians use one road with an island and, if wanted, a left-turn lane. See [Junctions](Junctions).
- **Tracks** run straight through junctions made in MapWorks. Turning tracks are not made yet.
- **New maps with real-world coordinates:** the *New map* dialog cannot make a map on the Earth yet. Existing maps that lie on the Earth by themselves (such as Berlin-Spandau) work, and any other map can be placed exactly. See [Satellite and Terrain](Satellite-and-Terrain).
- **Google pictures** are not offered: Google gives no satellite pictures to accounts billed in the European Economic Area, does not allow storing them, and charges for every session.

---

## Good to know

- **MapWorks writes maps for openOMSI.** Where openOMSI and OMSI 2 differ, openOMSI decides.
- **Pictures are not exported.** Aerial pictures, your own pictures and their settings stay in your project; they are for tracing and checking in MapWorks.
- **Heights do not follow a moved map.** If you move or turn a map on the Earth after loading terrain heights, load them again. See [Satellite and Terrain](Satellite-and-Terrain#your-pictures-follow-along).
- **Not yet checked in openOMSI:** [entry points](Entry-Points), rows that follow the slope ([Rows of Objects](Rows-of-Objects)) and the cant and skew of splines ([Roads](Roads#changing-roads)) follow what openOMSI's source code says. So far they have been checked in MapWorks itself.
- **Copying:** junctions made by MapWorks cannot be copied, and in a chrono variant a paste brings only the objects themselves ([Objects](Objects#copying-and-pasting)).
- **Map settings:** they have no undo step, and changing the side traffic keeps to writes only the switch; roads and AI paths that exist stay as they are ([Map Tiles and New Maps](Map-Tiles-and-New-Maps#changing-the-settings-of-a-map)).
- **Languages:** the interface comes in eight languages; only English and German are written by hand, the rest are machine translations. Error messages that come from reading or writing OMSI files stay English. See [Languages](Languages).
- **Levelled water:** loading terrain heights lays lakes, rivers, docks and the sea flat (see [Satellite and Terrain](Satellite-and-Terrain#terrain-tab)). Each body of water has one surface, so a long river that really falls is too flat over some kilometres, and rivers that OpenStreetMap only has as a line stay as the data has them.
- **A map of your installation is never written.** Only an explicit export writes a copy; see [Saving and Exporting](Saving-and-Exporting).

If you find something that is missing and should not be, [report it](Reporting-a-Bug).

---

[Back to Features and Functions](Features-and-Functions)
