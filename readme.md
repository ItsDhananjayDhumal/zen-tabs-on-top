# Tabs on Top

In compact mode, the tabs sit in a row under the address bar and appear together with it.
Turn compact mode off and Zen's normal left sidebar is back.

## Install

For Zen on Windows, tested with Zen 1.28b. Download this repository (Code > Download ZIP) and unpack it.
Run `Install.cmd`, accept the Windows prompt, close every Zen window and open Zen again.
It adds the mod to your Zen profile and a small script to Zen's program folder, which lets Zen scroll,
drag and animate tabs sideways.

## Use

- **Move the mouse to the top edge** to show the toolbar and tabs.
- **Pinned tabs and essentials** are icons only.
- **Every tab is a rounded tile**, and the one in use is brighter.
- **Drag** a tab sideways to move it. Drop it left of the divider to pin it, right of it to unpin it.
  Hold it over the middle of another tab to open both side by side.
- **Mouse wheel** over the tabs scrolls them when the row is full.
- **Ctrl+Tab / Ctrl+Shift+Tab** go to the next / previous tab in the row. Firefox's window of tab
  previews stays off while this mod is on, whatever the "recently used order" setting says.
- **New tabs** open at the right end; links open next to the tab they came from.
- **Hold Ctrl while switching tabs** and the bar stays down until you let go, like Alt+Tab in
  Windows. Needs Zen's "flash popup" setting to be on.
- **Opening or closing a tab** shows the bar for at least 1 second, longer while Ctrl is held.
- **The mouse can go a little below the bar** without closing it, and it closes a moment after the
  mouse leaves.

## Change the times

Settings > Zen Mods > the gear next to Tabs on Top. Changes work at once. Use seconds, for example 1.5
(the mouse distance is in pixels). An empty or invalid value means the default.

## Turn it off, or remove it

Settings > Zen Mods has a switch for Tabs on Top. `Uninstall.cmd` removes it completely.

## Adjust sizes

At the top of `chrome.css`: `--tot-row` (row height), `--tot-tab` (tab height),
`--tot-tab-max` and `--tot-tab-min` (tab width), `--tot-pinned` (pinned tab width).
`--tot-tile` further down is the strength of the tiles (12%).
Run `Install.cmd` again afterwards and restart Zen.

## After a Zen update

If dragging tabs or the mouse wheel stops working in the row, run `Install.cmd` again.
