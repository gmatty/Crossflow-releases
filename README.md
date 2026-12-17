<img src="icon.png" width="128" alt="Crossflow icon">

# Crossflow

Crossflow is a macOS menu bar app for people with more than one display. It lets the cursor cross the parts of a display edge that macOS treats as a wall.

When two displays sit side by side but differ in size or are offset, part of the shared edge has no display on the other side. The cursor stops there, even though another display lies further along the same edge. When you push into such a dead stretch, Crossflow moves the cursor to the display on the other side.

## Requirements

- macOS 14 or later
- Two or more displays

## Install

1. Download the latest `Crossflow-<version>.dmg` from the [Releases](../../releases/latest) page.
2. Open it and drag Crossflow to the Applications folder.
3. Open Crossflow from Applications. Its icon appears in the menu bar.

Crossflow is signed and notarized by Apple.

## Permission

Crossflow reads mouse movement, so macOS requires the Input Monitoring permission. It does not read the keyboard, it does not change or block any event, and it sends nothing over the network.

If the Crossflow menu shows "Permission needed":

1. Choose **Open Input Monitoring Settings…** from the Crossflow menu.
2. Add Crossflow to the list with the **+** button, and turn it on.

Crossflow notices the change within a few seconds.

## Use

Crossflow has no window. Its menu in the menu bar holds every setting.

| Item | What it does |
| --- | --- |
| Enabled | Turns Crossflow on or off. |
| Default Mode | The mode for every edge that has no setting of its own. |
| One submenu for each edge | The mode for that edge, and a switch for each dead stretch on it. |
| Status line | Shows whether Crossflow is active, and if not, why. |

The two modes:

- **Full Edge** (the default) maps the whole side of one display onto the whole side of the other. The cursor lands at the same relative height or width, so ordinary crossings also shift sideways.
- **Dead Areas Only** leaves ordinary crossings alone. From a dead stretch, the cursor lands on the nearest point of the display on the other side.

An edge can also be set to **Off**. Settings for edges are stored for each arrangement of displays.

Crossflow leaves hot corners alone: a push into a corner that has a hot corner action does not cross.

## Known limits

- Where a dead stretch meets another edge at an inside corner, one continuous push can carry the cursor across and back.
- It does not start at login. Start it by hand.

## Problems

Report a problem on the [Issues](../../issues) page. Say which macOS version you use and how your displays are arranged.
