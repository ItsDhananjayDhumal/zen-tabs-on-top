# Tabs on Top

A mod for [Zen Browser](https://zen-browser.app) on Windows. In compact mode, your tabs sit in a row under
or above the address bar and slide in together with it, instead of living in the left sidebar.

![The toolbar and tabs slide in when the mouse reaches the top edge](images/bar.gif)

Turn compact mode off and Zen's normal sidebar is back, unchanged.

## What it looks like

![The same row in Zen's light theme](images/light.png)

![The tabs above the address bar](images/above.png)

- A switch in the settings puts the tabs above the address bar, as in the second picture.
- The look follows Brave: the tab in use is a rounded tile in the same colour as the address bar row, the others are
  plain with a thin line between them.
- With many tabs, they shrink to fit, down to their icon.
- Pinned tabs and essentials shrink to their icon.
- It follows Zen's light and dark themes.

## Install

1. Download this repository (**Code > Download ZIP**) and unpack it.
2. Run `Install.cmd` and accept the Windows prompt.
3. Close every Zen window and open Zen again.

The installer adds the mod to your Zen profile and puts a small script in Zen's program folder. Zen scrolls,
drags and animates tabs up and down only; the script lets it do so sideways. Before it changes anything, it saves
a copy of your mod list in the `backup` folder next to it.

### Zen settings it needs

The row appears only when Zen hides both the sidebar and the toolbar:

| Setting | Value | In `about:config` |
|---|---|---|
| Toolbar layout | Multiple toolbars | `zen.view.use-single-toolbar` = `false` |
| Compact mode | On, with **Hide both** | `zen.view.compact.hide-tabbar` and `zen.view.compact.hide-toolbar` = `true` |
| Briefly show the toolbar when switching tabs in compact mode | On, if you want the bar to show for keyboard shortcuts | `zen.view.compact.toolbar-flash-popup` = `true` |

## Using it

| Do this | What happens |
|---|---|
| Move the mouse to the top edge | The toolbar and tabs slide in |
| <kbd>Ctrl</kbd>+<kbd>Tab</kbd>, <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Tab</kbd> | Go to the next or previous tab in the row |
| Keep <kbd>Ctrl</kbd> held | The bar stays until you let go, like Alt+Tab in Windows |
| <kbd>Ctrl</kbd>+<kbd>W</kbd> | Closes the tab and picks the next one as Chrome and Brave do (see below) |
| Rest the mouse on a tab | A small card shows its title, address and memory usage |
| Open or close a tab | The bar shows for at least 1 second |
| Scroll over the tabs | Moves the row, if the tabs do not fit (see below) |
| Drag a tab | Moves it. Left of the divider pins it, right of it unpins it |
| Hold a dragged tab over the middle of another | Opens both side by side |

After closing a tab:

- A new tab you opened with <kbd>Ctrl</kbd>+<kbd>T</kbd> takes you back to the tab you came from, unless you
  switched to another tab in between.
- Tabs opened from links take you to the next one from the same page, then back to that page.
- Otherwise you go to the tab on the right, or on the left if there is none.

Tabs shrink as you open more. Below 20 px each (about 55 tabs in a 1280 px wide window), the row scrolls, so every
tab stays within reach. A setting makes it scroll earlier and keeps the tabs wide enough to read.

Tabs of the same site can share memory. The card then shows an equal part for each of them.

New tabs open at the right end, and links open next to the tab they came from. The mouse can slip a little below the
bar without closing it. While the mod is on, the Ctrl+Tab window with tab previews stays off.

## Settings

**Settings > Zen Mods > the gear next to Tabs on Top.** Changes work at once.

| Setting | Default |
|---|---|
| Tabs above the address bar, like Brave and Chrome | Off (below it) |
| Scroll the tabs when there are too many | Off (they shrink to fit, like Brave and Chrome) |
| After opening or closing a tab, the bar stays for at least | 1 s |
| After you let go of Ctrl, the bar stays for | 0 s |
| After switching tabs without Ctrl, the bar stays for | 0.8 s |
| After the mouse leaves the bar, it stays for | 0.3 s |
| The mouse may go this far below the bar | 10 px |
| Time the bar takes to slide in or out | 0.15 s |
| Time a tab takes to grow or shrink when opened or closed | 0.16 s |
| Time tabs take to slide into place after dragging | 0.2 s |

<details>
<summary>Change sizes and colours</summary>

Edit these in `chrome.css`, run `Install.cmd` again and restart Zen.

| Name | What it is | Default |
|---|---|---|
| `--tot-row` | Height of the row | 40px |
| `--tot-tab` | Height of a tab | 32px |
| `--tot-bar` | Height of the address bar row | 44px (Zen's 38px + 6px) |
| `--tot-tab-max`, `--tot-tab-min` | Widest and narrowest tab | 220px, 20px (92px when the row scrolls) |
| `--tot-active-min` | Narrowest the tab in use gets | 64px (92px when the row scrolls) |
| `--tot-pinned` | Width of a pinned tab | 36px |
| `--tot-surface` | Address bar row and tile of the tab in use (light theme, dark theme) | 90% white, 14% white |
| `--tot-tile-hover` | Tile under the mouse | 8% |
| `--tot-line` | Line between tabs | 18% |

</details>

## Turn it off or remove it

Settings > Zen Mods has a switch for Tabs on Top. `Uninstall.cmd` removes it completely.

## Good to know

- Made for and tested with Zen 1.28b on Windows 11.
- If dragging or scrolling the tabs stops working after a Zen update, run `Install.cmd` again.
- Goes well with [My New Tab](https://github.com/ItsDhananjayDhumal/zen-new-tab), a customizable new tab page for Zen.

## License

[MIT](LICENSE)
