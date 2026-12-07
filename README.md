# LFGcopy

LFGcopy is a World of Warcraft addon that gives you a cleaner, more useful view of Looking for Group search results. It turns the default LFG list into a compact panel with group headers, simplified dungeon/raid labels, role-aware player display, and quick copy actions for names and WarcraftLogs links.

## What it does

- Opens a movable window with the current LFG search results.
- Shows each group with:
  - leader name
  - member count
  - abbreviated dungeon/raid activity names
  - the leader’s comment/description
  - player names with class colors and role icons
- Lets you collapse or expand groups by clicking the leader line.
- Provides quick actions for players:
  - left-click: copy the player name
  - shift + left-click: copy a WarcraftLogs link
  - right-click: run /who in chat
  - shift + right-click: open a small context menu with more options
- Includes filters for:
  - search text
  - “trinket only” mode for groups that contain a marked mage
- Supports a default keybind and slash commands.

## Features in more detail

### Group display

Each LFG result is shown as a grouped row with a compact header and optional expanded details. The addon tries to keep the UI readable by shortening common dungeon and raid names, such as:

- HFR for Hellfire Ramparts
- BF for Blood Furnace
- ShH for Shattered Halls
- Kara for Karazhan
- BT for Black Temple

### Role handling

Player role icons are shown based on the role data returned by the game API. The addon tries to infer the most useful role for display and will prefer the role information that makes the most sense for the listing type.

### Member levels

Levels are shown only where they matter: next to players who are **below the level cap of the client you are running** (60 on WoW Forever 1.60.x, 70 on TBC, and so on), so max-level groups stay exactly as clean as before. The cap is read from the game itself, not hardcoded.

- Each below-cap player gets a muted grey level in front of their class-colored name, e.g. `42 Lowbie`.
- The group header gets the range of its below-cap members next to the member count, e.g. `Mez (3) [42-58]`. Groups made entirely of max-level characters get no suffix.
- Hovering a player button shows `Level N` in the tooltip.
- Two title-bar toggles control it: **Lv: ON/Off** (numbers next to names) and **Rng: ON/Off** (the range on the header). Both default to on.

If the client withholds the level (WoW Forever runs the retail secret-value system, and LFG data can become unreadable inside restricted content), the addon simply shows nothing instead of erroring.

### Trinket filter

The addon has a “Trinket: ON/OFF” toggle that highlights groups containing a mage who is marked as owning a trinket. It looks for a global table of mage names from another addon’s saved data, with a built-in fallback list.

## Installation

1. Copy the LFGcopy folder into your World of Warcraft Interface/AddOns directory.
2. Make sure the folder is named exactly:
   - Interface/AddOns/LFGcopy
3. Reload your UI or restart the game.
4. Open the addon with:
   - /lfgcopy
   - or use the default keybind Alt+I

## Usage

### Commands

- /lfgcopy - toggle the addon window
- /lfgcopyroles - print raw LFG role/debug information for the current search results

### Controls

- Click the leader name to collapse or expand a group.
- Right-click the leader name to whisper the leader.
- Click a player name to copy it.
- Shift-click a player name to copy a WarcraftLogs link.
- Use the search box to filter results by leader, activity, or member name.
- Use the Lv and Rng buttons on the title bar to switch the level displays on or off.
- Use the trinket toggle to show only groups with a marked mage.

## Configuration

The addon is mostly ready to use out of the box. If you want to change the trinket-owner source, edit the configuration values at the top of LFGcopy.lua:

- TRINKET_DB_GLOBAL: the global table name used for the mage owner list
- TRINKET_FALLBACK: a manual fallback list of names
- WCL_SUBDOMAIN: set the WarcraftLogs subdomain if you need a different region style

## Notes

- The addon uses Blizzard’s LFG List API and will only work in a client/session where those APIs are available.
- The addon requests fuller member information for search results so that more players show up correctly.
- Some Blizzard-provided strings such as comments are displayed as text but may not be programmatically copyable. The group title and comment are protected "Kstrings" on both TBC and WoW Forever: the client swaps in the real text only when drawing it, so the addon can show them but cannot read, compare, lowercase or search inside them. Searching by description therefore cannot match, and player levels are read from the separate (unprotected) member API.

## Author

This addon was created as a lightweight LFG helper focused on copy actions, role visibility, and cleaner grouping.
