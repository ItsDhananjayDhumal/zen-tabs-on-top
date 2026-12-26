# Tabs on Top

A mod for [Zen Browser](https://zen-browser.app) on Windows. In compact mode, your tabs sit in a row under
the address bar and slide in together with it, instead of living in the left sidebar.

![The toolbar and tabs slide in when the mouse reaches the top edge](images/bar.gif)

Turn compact mode off and Zen's normal sidebar is back, unchanged.

## What it looks like

![The same row in Zen's light theme](images/light.png)

- Every tab is a rounded tile in Zen's own style, and the one in use is brighter.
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
| Open or close a tab | The bar shows for at least 1 second |
| Scroll over the tabs | Moves the row when it is full |
| Drag a tab | Moves it. Left of the divider pins it, right of it unpins it |
| Hold a dragged tab over the middle of another | Opens both side by side |

New tabs open at the right end, and links open next to the tab they came from. The mouse can slip a little below the
bar without closing it. While the mod is on, the Ctrl+Tab window with tab previews stays off.

## Settings

**Settings > Zen Mods > the gear next to Tabs on Top.** Changes work at once.

| Setting | Default |
|---|---|
| After opening or closing a tab, the bar stays for at least | 1 s |
| After you let go of Ctrl, the bar stays for | 0 s |
| After switching tabs without Ctrl, the bar stays for | 0.8 s |
| After the mouse leaves the bar, it stays for | 0.3 s |
| The mouse may go this far below the bar | 10 px |
| Time the bar takes to slide in or out | 0.15 s |
| Time a tab takes to grow or shrink when opened or closed | 0.16 s |
| Time tabs take to slide into place after dragging | 0.2 s |

<details>
<summary>Change sizes and tile strength</summary>

Edit these in `chrome.css`, run `Install.cmd` again and restart Zen.

| Name | What it is | Default |
|---|---|---|
| `--tot-row` | Height of the row | 34px |
| `--tot-tab` | Height of a tab | 28px |
| `--tot-tab-max`, `--tot-tab-min` | Widest and narrowest tab | 220px, 92px |
| `--tot-pinned` | Width of a pinned tab | 34px |
| `--tot-tile` | Strength of the tiles | 12% |

</details>

## Turn it off or remove it

Settings > Zen Mods has a switch for Tabs on Top. `Uninstall.cmd` removes it completely.

## Good to know

- Made for and tested with Zen 1.28b on Windows 11.
- If dragging or scrolling the tabs stops working after a Zen update, run `Install.cmd` again.
- Goes well with [My New Tab](https://github.com/ItsDhananjayDhumal/zen-new-tab), a customizable new tab page for Zen.

## License

[MIT](LICENSE)
