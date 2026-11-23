# OMSI MapWorks

OMSI MapWorks is a Windows editor for maps of the bus simulator **OMSI 2**. It reads maps straight from your OMSI installation, shows them from above and in 3D, and lets you build roads, junctions, markings, terrain and scenery. Maps are written to work in [openOMSI](https://github.com/openOMSI-org/openOMSI).

![MapWorks: a map from above with the bottom bar](images/window-overview.jpg)

**Maps of your installation are never changed.** Edits go into a project, and only *Export to OMSI...* writes a map: a separate copy in its own folder. **Maps you make with MapWorks are your own:** they open ready to edit, and their export goes back into their own folder.

## Install

Download `OMSI-MapWorks-<version>-Setup.exe` from the [latest release](https://github.com/Tiegertosch/Omsi-2-Mapforger/releases/latest) and run it. It installs MapWorks for you alone, without administrator rights, into `%LOCALAPPDATA%\Programs\OMSI MapWorks` unless you choose another folder. See [Installing, Updating and Removing](Installing-Updating-and-Removing).

## Where to start

- **[Getting Started](Getting-Started)**: open a map, save it as a project, export it.
- **[Features and Functions](Features-and-Functions)**: every part of MapWorks, with a page for each.
- **[Satellite and Terrain](Satellite-and-Terrain)**: put your map on the Earth, with aerial pictures and real terrain; placing an existing map exactly.
- **[Contour Lines](Contour-Lines)**: the shape of the ground as lines, while you plan roads.
- **[Traffic Lights](Traffic-Lights)** and **[Timetables](Timetables)**: the signals of a crossing, and the lines and their departures.
- **[Keyboard Shortcuts](Keyboard-Shortcuts)**: all keys at a glance.
- **[Languages](Languages)**: eight interface languages, and how to add or correct one.

## What you need

- Windows, 64-bit
- An OMSI 2 installation (MapWorks reads maps, objects and textures from it; nothing of OMSI is included)
- openOMSI to drive the maps you make (recommended; MapWorks follows openOMSI where it and OMSI 2 differ)

## Good to know

- MapWorks is under active development. See [Limitations](Limitations) for what it cannot do yet.
- Objects and road types you make in MapWorks are stored in your installation under `Sceneryobjects\Mapforge\<project>` and `Splines\Mapforge\<project>`, so OMSI and openOMSI find them.
- Something wrong? [Report a bug](Reporting-a-Bug) from inside MapWorks.
- MapWorks is free software under the GNU AGPL-3.0.
