# Stop Sync

A Sierra Chart study (ACSIL): hold **a shortcut you choose** (default `Alt`) while you drag **one** stop in the DOM or a chart, and the other working stops on the same side (same symbol and trade account) follow.

- Move to the same price or keep the distance
- Choose which stops follow: all, same price only, or within a range
- Optional protection: only tighten, minimum distance to the market
- Shortcut of your choice: `Alt`, `Ctrl` or `Shift`, optionally with a second modifier and a letter, F-key, Space or Tab
- Hold, toggle or always on
- It never submits new orders and never cancels orders. It only modifies existing stops.

## Install

1. Copy `AltMoveAllStops.cpp` to `C:\SierraChart\ACS_Source`.
2. In Sierra Chart, build it with Analysis >> Build Custom Studies DLL.
3. Add the study to a chart. In Sierra Chart it is listed as "Alt Move All Stops".

## Needed

- Trade >> Auto Trading Enabled - Global **and** Auto Trading Enabled - Chart.
- Sierra Chart in `C:\SierraChart`. The settings are shared between all charts through `C:\SierraChart\Data\AltMoveAllStops.cfg`; this path is fixed in the source.

Try it in simulation mode first.
