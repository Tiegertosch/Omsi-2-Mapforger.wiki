# Installing, Updating and Removing

OMSI MapWorks installs for you alone, without administrator rights. This page shows how to install it, how updates reach you, how to remove it, and where it keeps its files.

![The setup window: the folder to install into and the two shortcuts](images/setup-choose.png)

**On this page:** [Install](#install) · [Updates](#updates) · [Remove](#remove) · [Without the setup](#without-the-setup) · [Where MapWorks keeps its files](#where-mapworks-keeps-its-files)

---

## Install

1. Download `OMSI-MapWorks-<version>-Setup.exe` from the [releases](https://github.com/Tiegertosch/Omsi-2-Mapforger/releases).
2. Run it. The first page asks where to install: `%LOCALAPPDATA%\Programs\OMSI MapWorks` unless you choose another folder with **Browse...**. If you pick a folder that already holds other files, MapWorks makes a folder *OMSI MapWorks* of its own inside it.
3. Tick whether you want a **Start menu shortcut** and a **desktop shortcut**.
4. Press **Install**. The setup shows its progress and then says it is done; from there you can start MapWorks.

![The setup at the end: MapWorks is installed](images/setup-done.png)

Installing over an older version **replaces** it. Your projects, maps and settings stay.

MapWorks reads maps, objects and textures from your OMSI 2 installation; nothing of OMSI is included in the setup.

---

## Updates

- MapWorks looks for a new release on GitHub **when it starts**, at most once a day, and tells you only when there is one. **Help > Check for updates...** looks at once.
- The update window shows the new version and its notes.
- **Install and restart** downloads the update, checks it, closes MapWorks, swaps the program files and opens your project again. If a file cannot be replaced, the old version comes back and the status line says why.
- **Skip this version** stops reminders for that version.
- Untick **Check for updates when MapWorks starts** to look only by hand.
- If MapWorks may not write into its own folder (a copy in *Program Files*, for example), the window offers the release page instead of installing.

---

## Remove

- In Windows, open *Settings > Apps*, choose **OMSI MapWorks** and press *Uninstall*.
- Or run `Uninstall OMSI MapWorks.exe` in MapWorks' folder.

Either way removes the program, its shortcuts and its entry in the app list. **Your projects, maps and settings stay.** A copy of MapWorks that you unpacked by hand instead of installing is left alone: delete its folder yourself.

---

## Without the setup

The release also has `OMSI-MapWorks-<version>-win64.zip` with the same program. Unpack it anywhere and start `OMSIMapWorks.exe`. Updates work there too, as long as MapWorks may write into the folder.

---

## Where MapWorks keeps its files

| What | Where |
|---|---|
| The program | `%LOCALAPPDATA%\Programs\OMSI MapWorks` (or the folder you chose) |
| Projects of maps made with MapWorks | `Documents\OMSI MapWorks\Projects` |
| Projects you save yourself | wherever you choose, as `<Name>.omproj` with a folder `<Name>.workspace` beside it |
| Bug reports | `Documents\OMSI MapWorks\Bug reports` (see [Reporting a Bug](Reporting-a-Bug)) |
| Downloaded map tiles for aerial pictures | `%LOCALAPPDATA%\OMSI MapWorks\Cache\Tiles` |
| Zoom copies of aerial pictures | `%LOCALAPPDATA%\OMSI MapWorks\Cache\Sharp`, held below 2 GB (see [Satellite and Terrain](Satellite-and-Terrain#disk-space)) |
| Your keys and tile servers for picture sources | `%LOCALAPPDATA%\OMSI MapWorks\imagery-sources.txt`, never in a project |
| Objects and road types you make | in your OMSI installation under `Sceneryobjects\Mapforge\<project>` and `Splines\Mapforge\<project>` |
| The log of the last run | `%USERPROFILE%\AppData\LocalLow\OMSI MapWorks\OMSI MapWorks\Player.log` |

The objects and road types you make live in the installation so that OMSI and openOMSI find them. Share them along with an exported map.

---

[Back to Features and Functions](Features-and-Functions)
