# Org Chart

An org chart and move planner in a single web page, kept in a file you own.

There is nothing to install, no server and no account. The page makes no internet connections. Put it in a folder, including one that syncs such as OneDrive, and open it in Chrome or Edge on a computer.

## Setup

1. Put `org-chart.html` in a folder of its own.
2. Open it and click **Connect folder**. Choose the same folder.
3. Agree to create a new data file.

Next time the chart opens by itself. The browser may ask you to click **Click to reconnect** before it lets the page save again.

## Using it

- **Tiles:** position number, AFSC and grade on top, duty title in the middle, incumbent at the bottom. Click a tile to edit it in the side panel, including the billet description and the Unfunded checkbox. Unfunded tiles are striped with a dashed border.
- **Building the chart:** click **Add the top position**, then **Add a position under this**. You can also drag a position number from the Positions list onto a tile: an empty tile takes it, a filled tile gets a new position underneath, and a tile's edge gets a new position beside it. To start a separate branch, drag it onto open space.
- **Moving a branch:** drag a tile, and everything under it moves too. While you drag, the branch dims where it is, and the drag picture shows how many positions come along ("+ 12 below").
  - Drop on the **middle** of a tile to put the branch underneath it. The tile is outlined.
  - Drop on a tile's **left or right edge** to put the branch beside it, in that spot, under the same supervisor. In a stacked column, use the **top or bottom edge**. A blue bar shows where it will land. This does what **Move earlier** and **Move later** do, in one step.
  - Drop on **open chart space** or on **Whole chart** to make it top level.
  - A branch can't be dropped into itself; the pointer shows it isn't allowed.
  - Near the chart's edges, it scrolls while you drag.
  - The side panel's **Change** button changes the supervisor by clicking.
- **Offices:** type an office symbol in a tile's **Office symbol or section** box, and a small colored box with that name appears above the tile. Leave it blank on tiles that belong to the office above. Each office has its own color everywhere. The **Offices** checkbox at the top hides the names.
- **Projected gains and losses:** click a name in the People list, or **Mark projected gain or loss…** in the side panel, to mark someone as a projected gain or loss with an optional date and note. Marked people get a GAIN or LOSS tag on their tile and their own filters in the People list (sorted by date). Collapsed tiles count the gains and losses under them. **+ Add person** can mark an inbound person as a gain right away.
- **Dragging a person onto the chart** works like dragging a position: onto an empty tile to fill it, onto open space to start a new branch, or onto a filled tile to add them underneath or replace who is there. A new tile, or an empty one without a number, takes the person's position from the UPMR import.
- **Adding a position:** **+ Add position** under the Positions list, for a billet not in the position list yet. Position number, grade and AFSC are required. A position's office symbol goes onto any tile made from it.
- **Placing people:** drag a name from the People list onto a tile, or type the name in the panel's Incumbent box. If the person is already on another tile, the page asks whether to move them or put them in both.
- **Large charts:** **Levels** sets how deep the chart opens. A collapsed tile shows how many positions are under it, and how many are vacant or unfunded. To keep a wide chart narrow, each branch slides sideways into space its neighbours leave empty, so a small branch tucks in above the lower levels of a wide one, and each supervisor sits over the middle of their people. Tiles on one level line up, even when a long title makes one taller. Also, positions with no one under them stack in a column: all of a supervisor's team when none of them has anyone under them, or else in one column at the start of the row, beside the ones that do. **Team layout** in the panel changes this for one supervisor: **Spread across in a row**, or **Column**, which stacks everything below that position as an indented list, so a large branch takes the width of one tile. Double-click a tile to show only its branch, and use the trail at the top to go back. **Find** jumps to any name, number, AFSC or title. Drag open space to move around, and scroll the mouse wheel (or pinch on a trackpad) to zoom in and out (50% to 200%) where the pointer is. **Zoom** at the top does the same in steps.
- **Checks:** duplicate position numbers are allowed but outlined on their tiles. Tiles also flag people on more than one tile and AFSC mismatches between incumbent and billet. The People and Positions lists show what is and isn't on the chart.
- **Planning moves:** click **Proposed** to copy the current chart, then rearrange people there. Changed tiles get a green edge. **Moves** lists who goes where and what is left vacant. You can export that list, or make the proposed chart the current one.
- **Export CSV:** the whole chart (or one branch), people, positions or moves. Excel opens these. Excel drops leading zeros from numbers, so open the file with Data › From Text/CSV and set that column to Text if your position numbers start with 0.
- **Print** prints the branch on screen on landscape pages. A chart too wide to read on one page can print as an overview (the top positions over a grid of the ones right under them) followed by a page for each section, with a wide section's branches wrapped onto rows; or all on one page, small. Ctrl+P always prints one page.

## Importing

**Import** reads `.xlsx` or `.csv` files, or a file dropped onto the page. It finds the row with the column names, even under a title and an "As of" line, says what the file looks like, and lets you pick another kind. Check or change the column matches before you import.

- Built for the usual files: the Alpha roster (people, with RNLTD), the UMD (positions with funding, office symbol and effective dates) and the UPMR (positions with the people in them). It also reads the CSV files this page exports.
- Position numbers show as #######.#X (seven digits, a period, and the last two characters), so a UMD's 000013216K and a UPMR's 00013216K both become 0001321.6K and match. Ranks stay exactly as each file or you wrote them. The zero a UMD puts in front of officer AFSCs is dropped (013S4 becomes 13S4).
- Names become "Last, First M.", from files with a comma (LAST, FIRST MIDDLE) or without one (LAST FIRST MIDDLE). Suffixes such as JR or III are left off so the same person matches across files. A file without a comma can't show a two-word last name; fix those by hand.
- When no name matches exactly, a close spelling of one person counts as a match: VAN ALLEN, PETER Q and VAN ALLEN PETER Q, or SMITH-JONES and SMITH JONES. The longer spelling is kept. If one person still ends up listed twice, click either name and choose **Same person as** to combine them: the one in the latest import stays and takes over the other's tiles and positions.
- **Leave out:** when a funding column is chosen, you can leave out unfunded positions, and any other funding value such as OTHER. UMD rows not in effect today (by EFF and THRU) are always left out.
- Kinds: a roster, a position list, positions with their incumbents in one file (such as a manning document), or a chart exported from this page. A workbook with a roster on one sheet and positions on another can import both, one after the other.
- Positions with incumbents: imports both lists without marking anything missing, since such a file covers only part of the unit. A position on several rows (authorization on one, person on another) becomes one position. Each position remembers who is in it, so dragging it from the Positions list onto the chart brings its incumbent along (unless they're on the chart already). The Positions list shows the incumbent, and the People list shows which position a person not yet on the chart is in. It can also put each person on the current chart's tile with their position number. It only fills a vacant tile that is the only one with that number, and skips people already on the chart.
- Chart export: rebuilds the chart from Level (or "Reports to position number"), and you choose whether it replaces the current chart or becomes the proposed one. Names are matched to the roster; names not on it are added to People by hand. Keep the Tile ID column so the proposed chart still compares tile by tile. A Moves export is a report and can't be imported.

- Roster: name, grade and AFSC. Projected gains and losses come only from RNLTD: an RNLTD column, when the file has one, marks each person with a date there as a projected loss on that date. A blank RNLTD clears only marks an earlier RNLTD import made, and a file without the column leaves every mark alone. Marks you make by hand stay unless the RNLTD gives that person a date. Columns such as SSN, birth date, home address and phone are never read in. You can choose to keep other columns, such as DEROS.
- Positions: position number, AFSC, grade and funding status. "Unfunded", "Not funded", "U", "N", "No" or "0" mark a position unfunded, and tiles with that number follow it.
- Importing again updates people (matched by name) and positions (matched by number). Anyone or any number missing from the new file is marked, not deleted.
- **Remove…** under each list removes the entries that aren't on the chart (current or proposed), or the ones missing from the latest import. Removing people who are missing from the roster also takes them off the chart, and their tiles become vacant. Removing positions leaves tiles as they are. There is no undo, so export a CSV first if you may need the list.
- Older `.xls` files, and protected or labeled workbooks, need to be saved as `.xlsx` or CSV first.

## Good to know

- **Not encrypted.** Anyone who can open the folder can read the chart. Keep it somewhere approved for what it holds.
- **Built for one person at a time.** Each save starts from the latest file and won't overwrite a tile that changed elsewhere. Let the folder finish syncing before you switch computers.
- **Use a data file you trust.** The page loads it as a script so it can open by itself.

| File | Contents |
|---|---|
| `org-chart.html` | The page |
| `org-chart-data.json` | Your chart, people and positions. Keep this name so the page can find it |
