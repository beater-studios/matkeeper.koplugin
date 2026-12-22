# Matkeeper: design and tools

How the plugin works inside, for anyone who wants to understand the code or change it. To install and use it, see the [README](../README.md). A Beater Studios table counter for trading card games in KOReader, made for e-ink. `matkeeper` is the plugin identifier. The name means the keeper of the playmat, the mat a card game is played on.

## Status

- **0.1.4 (2026-12-21):** a table left idle for a long time no longer makes KOReader's auto suspend spin in a loop that could freeze a Kindle when it went to sleep, and the player who plays has a thick frame on the card's edge, so the name and the pass button keep their margin. Tested in the desktop emulator, with KOReader's real auto suspend in a simulated clock, and installed on the Kindle.
- **0.1.3 (2026-12-10):** whose turn it is in Magic, with a pass button in the block of the player who plays and the turn going clockwise; in narrow blocks the table map goes under the name; "Yesterday" in past matches follows the calendar. Tested in the desktop emulator.
- **0.1.2 (2026-11-16):** fast taps on the commander map count instead of closing it, and a player's own dialogs turn with the rotate button, after a second report from the same player. Installed on the Kindle for testing.
- **0.1.1 (2026-11-14):** commander damage by seat, on a small map of the table in each block and a large one in the player's counters, which come in two tabs, after a report from a player on a Kobo Clara. Tested in the desktop emulator, not yet on a device.
- **0.1.0 (2026-11-08):** Magic: The Gathering (Standard, Commander, Two-Headed Giant, Brawl, Custom) and the Pokémon TCG as a turn panel, layouts for 2 to 6 players, dice, coins, clock, undo, log and past matches. Tested in the desktop emulator and installed on the device for testing.

## Rules and sources

Magic values come from the Comprehensive Rules of 2026-11-06: starting life (103.4, 810.4, 903.12f), poison (704.5c, 810.8d), commander damage of 21 in combat (903.10a), partners counted apart for damage and tax (702.124d), tax of 2 per cast (903.8), Brawl without commander damage (903.12h). The Custom format keeps the same numbers for poison (10) and commander damage (21) and lets the players turn each rule on or off and pick the starting life (1 to 999); `Match.custom_format` turns those choices into a format table, saved with the match. The rules let players agree on any method to decide who chooses who starts (103.1); the plugin offers a d20 for everyone, and the highest chooses.

Pokémon values come from the official rulebook of the Scarlet & Violet era and the Professor Program update of February 2026: Energy, Supporter, Retreat and Stadium once per turn; no attack and no Supporter for the player who goes first on their first turn; the coin flip winner chooses who starts; Checkup between every turn for both Active Pokémon in the order Poisoned, Burned, Asleep, Paralyzed; Poisoned puts 1 damage counter (some cards more), Burned 2 and then a coin, Asleep a coin, Paralyzed recovers after its owner's next turn; Asleep, Confused and Paralyzed replace each other, Burned and Poisoned use markers and stay; a new Poisoned or Burned replaces the old one; going to the Bench, evolving or devolving removes every condition.

Damage, prizes and the Bench are not tracked on purpose: they stay on the physical table, where dice and markers do it better than configuring each Pokémon on an e-ink screen.

## Code

| File | What it does |
|---|---|
| `rng.lua` | Park-Miller generator, so tests can repeat a sequence. |
| `layouts.lua` | Layout generation, cell rectangles, suggested seats and the conversion of touches into a seat's coordinates. |
| `games/magic.lua`, `games/pokemon.lua` | The formats and numbers of each game. |
| `match.lua` | The match: players, life and counters, conditions and Checkup, turns, dice and coins, the clock, the log, undo and saving. No screen code. |
| `history.lua` | Past matches, newest first, capped at 30. |
| `text.lua` | Durations, dates and log entries in the player's language. |
| `ui/draw.lua` | Colors, fonts sized in pixels, shapes, icon masks and pictures. |
| `ui/surface.lua` | The screen as panes, each drawn facing its seat (see below). |
| `ui/blocks.lua` | The Magic block, the Pokémon turn panel, the bar, the round menu button and the controls cell. |
| `ui/table_map.lua` | The table in miniature, turned to one player's view, for commander damage by seat (see below). |
| `ui/dialogs.lua` | Modal views: lists (with tabs, and two columns when lying down), keypad, dice, coins, Checkup, the coin call. |
| `ui/pages.lua` | Home, setup steps, past matches, a log and settings. |
| `ui/screen.lua` | The flow: setup, the table, dialogs, saving, the clock, the awake state and the Back key. |
| `state.lua` | Reads the settings file back, part by part (see Saving). |
| `screensaver.lua`, `portrait.lua`, `refresh.lua`, `awake.lua`, `sleep.lua`, `letters.lua`, `saved_state.lua` | Modules shared by the plugins of the project, copied unchanged: the cover on the sleep screen, portrait while open, the refresh count, the awake state, nothing drawn while asleep, cutting names without breaking a letter, and reading older saves. |

## Drawing at any rotation

Every pane of the screen (a block, the bar, a dialog) is drawn into a blitbuffer of its own. Before drawing, the buffer is rotated with `rotateAbsolute` to face its seat (bottom 0, left 90, top 180, right 270); the view draws in its owner's coordinates (`ctx.w` and `ctx.h` are the size the owner sees), and then the buffer is turned back to 0 and copied to the screen with a plain `blitFrom`, the fast path. KOReader's text, rectangles and colorized masks all honor the rotation, so the same view code serves every seat.

Touches go the other way: `Layouts.to_local` turns a point inside a pane into the owner's coordinates before matching the touch areas the view marked with `ctx:hit`. So "the right half of the block" is always the owner's right.

The round menu button is a transparent pane: it draws over a copy of what is under it, so it can sit on the junction of the blocks. Dialogs are a modal pane over the darkened screen, facing the player of the turn in Pokémon and a chosen side in Magic (a round button turns them; it sits at the top right corner of the screen whatever the side, so it can be tapped again in the same place, and dialogs that have it keep that corner clear). A player's own dialogs (counters, the player menu, the life keypad) face that player and have the same button, for whoever across the table is using them; the turn lasts until the dialog closes, and the large commander map turns with it, showing the table as the reader sees it. On the seats step the turn button of each block sits at its center, the one point that does not move when the block turns. The Pokémon panel is drawn only for a block wider than tall, so its blocks turn only between the two seats that see them that way (`Layouts.wide_seats`).

KOReader handles a whole batch of queued touches before it paints, and a dialog that the previous touch reopened has no touch areas until it is painted. So a tap that reaches a pane or a dialog never painted paints the screen first; without that, a fast second tap on the commander map counted as a tap outside and closed the dialog. `check_layout.lua` sends two taps without a paint between them.

A dialog redrawn after a tap is compared with the drawing on screen, in memory and a row at a time, and only the rectangle that changed is refreshed (the number of a cell, a counter row, the keypad digits). KOReader asks for the refresh after painting, so the rectangle is known by then. Behind an open dialog the panes keep their drawing until it closes, since redrawing them (a block whose life a commander dealt damage to, the minute clock) would change the darkened screen under the dialog and the whole screen with it. These small refreshes count towards the flash, but a flash due while a dialog is open waits for it to close. `check_layout.lua` taps the commander map 40 times, a counter row and the keypad, and checks that every refresh is small and the flash comes at the close.

Each pane keeps its buffer until it changes, so a tap redraws one block and refreshes only its rectangle with a `ui` refresh, which does not flash. `refresh.lua` counts them by what is on screen: a new page or the table opening flashes once (`full`), changes inside a page or the table do not, and a flash of the whole screen comes after 8 changes in a row on the pages (redrawn whole) or 30 pane refreshes at the table. The minute clock stays out of the count. After waking up, the next refresh flashes.

A pane whose view fails to draw does not lock the screen: the error goes to the log, and the pane shows a short message that leads back to home (or closes the plugin from home). The rest of the table keeps working.

The screen opens in portrait and ignores rotation while open (`portrait.lua`), giving the reader's rotation back on close, also when the opening fails; the blocks turn inside the portrait screen. The menu opens the screen protected, and a failed opening shows a warning in the reader's language. The Back key of devices with keys closes a dialog, goes back one setup step, leaves the table for home (the match stays) and closes the plugin from home.

## Whose turn it is

Magic tracks the player who plays (`Match.current`, which Pokémon already had). Their block has a thick frame over the card's own edge, outside the margin its content keeps, and a "Pass the turn" button in its bottom right corner, with the counters moved to its left; the block reads the turn when drawing, so a pass only redraws the table. A pass (`Match:pass_turn_magic`) hands the turn to the next player still in the game in turn order and counts a turn, logged as `pass` so the log heading names the player. The turn order is clockwise seen from above, to the left of each player as Magic passes the turn: `Layouts.turn_order` sorts the player cells by their angle around the centre of the table, so it follows the layout chosen and the seats of a grid go around its edge. The start roll gives the turn to the highest roll, "Whose turn" in the table menu chooses who plays without counting a turn (`Match:set_current`), undo brings it back with the rest of the snapshot, and a player out during their own turn hands it on. Matches saved by earlier versions had no player of the turn in Magic and start with the first player still in the game.

## Commander damage by seat

In formats with commander damage, each Magic block shows the table in miniature in its top right corner, turned to its player's view: the player's own seat is gray, and every other seat shows the damage that player's commander dealt, empty at 0 and inverted at the lethal 21. With partners, the seat shows the higher of the two, whole, since split the numbers would be too small to read; the large map shows both. A number needs no name, which keeps the blocks readable with default names ("Player 1"). The map takes the larger free space beside the life total (above the + mark, clear of a pending change) or above it, measured with a two-digit total so it does not change size as life goes up and down. In a block too narrow for the name beside the map, the map goes under the name, so the name keeps its width. The monarch and initiative badges sit under the name.

Tapping the map opens the player's counters on the Commander tab: the same map, large, with each opponent's name and damage, the left half taking and the right half giving (a hold moves 5), and partners in two strips. The other tab, Counters, has poison, energy, experience, rad, the commander tax and partners. Lying down (a player at a side of the table), when its rows do not fit in one column, the Counters tab uses two columns with the rows shared evenly, instead of pages; when they fit, the box keeps its usual width. `tools/koreader/check_layout.lua` opens both tabs from every seat, taps every half of the map, and checks that interface texts fit their boxes, also those made from a format ("Tax 1").

## Layouts

A layout is a list of bands (rows, or two columns) with one or two cells each; a cell is a player (`p`) or empty (`e`). The id encodes it: `r:p.pp.p` is one player at the top, two in the middle and one at the bottom. Every combination is generated and then filtered:

- band sizes must mirror (1-2-1, 2-2) or step (1-2, 2-2-1);
- an empty cell only completes a two-column grid: bottom right of a 2x2, middle right of a 2x3;
- every cell keeps at least 30% of the screen's smaller side.

That leaves 2 layouts for 2 players, 6 for 3, 5 for 4, 6 for 5 and 5 for 6. The face to face layout for two keeps a bar between the halves; layouts with an empty cell put the controls there; the rest get the round button at the gap junction closest to the center.

Suggested seats: cells in a band of two face the sides when there are three or more bands (or a single one); otherwise the first band faces the top and the last the bottom; columns face their side. The player turns any block on the seats step.

## Saving

`koreader/settings/matkeeper.lua` keeps the language, the current match (serialized after every change), the last setup and the layout and seats chosen for each game and player count. `koreader/settings/matkeeper_history.lua` keeps up to 30 finished matches with their logs, written only when a match ends.

`state.lua` reads every part on its own, so a part that cannot be read drops only itself: the language from a closed list, the last setup and the saved layouts only while their game, format, layout and seats still exist, the custom rules clamped, and the match through `Match.restore`, protected, which checks the type of each part, gives missing fields their defaults (a player saved before a field existed) and drops a match with a hole in the players or a format that left. A finished match never comes back. `tests/saves/` keeps files written by earlier versions, which `tests/state_spec.lua` and `check_layout.lua` open.

Undo keeps up to 60 snapshots of the players, the turn and the table states, without the clock (undoing must not turn time back) and without the log (it is cut back to its old length, keeping dice and coin results, which undo does not take back). Renaming a player and the last coin are kept too. Checkup coins are kept per turn outside the snapshots, so undoing or reopening the Checkup never flips a coin twice.

## Awake on the table

While the table is open the device stays awake (`awake.lua`): KOReader's auto suspend is paused and, on a Kindle, the idle timer of the system is reset every 4 minutes, as a touch would. powerd's `preventScreenSaver` is not used, so the power button still puts the device to sleep and a crash leaves nothing behind. Every touch at the table holds it for another 30 minutes; a table left without a touch for that long lets the device sleep again, and the next touch holds it once more. On a Kindle, the module also reports an input to KOReader every 4 minutes and once more on letting go, so KOReader's auto suspend never counts the table as idle: past its own timeout while paused, KOReader 2026.07 and earlier spin in a loop that floods powerd and froze the device when it went to sleep (koreader/koreader#16194, fixed on 2026-12-18). The device then sleeps when KOReader's auto suspend time runs out after the table lets it go, 15 minutes by default. While charging the timer is not reset, as KOReader also does, so a table left 10 minutes without a touch on the charger can still go to sleep.

While the device sleeps the screen draws nothing and its timers wait (`sleep.lua`): the minute clock, the life change waiting to go into the log and the idle limit run once when it wakes up, and the screen is repainted then.

## Sleep screen

If the device sleeps with the plugin open (the table keeps it awake, so this happens on home, during setup or with the power button) and the KOReader sleep screen is set to the book cover, `assets/screensaver.png` shows instead. `matkeeper/screensaver.lua` wraps KOReader's `Screensaver.setup`: KOReader picks the image as usual, and the plugin swaps it only when the topmost full-screen window is named `matkeeper_*`. Nothing is saved, so closing the plugin brings back the book cover; powering off, restarting and the other sleep screen modes are left alone. The image is 1200x1600, twice 600x800, drawn by `tools/make_assets.py` with the plugin's own art (no game logos). The same module is used by the other plugins of the project.

## Tools

- `tools/check.sh`: every check that runs without KOReader, the same on a computer and in the CI: the tests, the texts and the package.
- `tools/check_texts.lua "t:matkeeper/ui"`: the three languages have the same keys and format markers, no dashes and no brand of e-reader, and every key the screens read exists.
- `tests/table_spec.lua`: layouts, touch conversion, the rules of both games, undo, the clock, saving, the history and the log in every language.
- `tests/state_spec.lua`: the saves of earlier versions, a match round trip, content that left, a damaged save and fields missing from an older one.
- `tools/koreader/render_screens.lua`: opens the real screens in a headless KOReader, saves each as a PNG and checks the rotated touches.
- `tools/koreader/check_layout.lua`, run in four screen sizes by `tools/koreader/check_all_sizes.sh`: every page, table and dialog in the three languages, touch areas inside their pane, interface texts that do not fit, the version on the settings page, a match resumed by a new screen (also one saved by 0.1.0), the refresh modes, the Back key and a pane that fails to draw.
- `tools/koreader/fuzz_ui.lua`, with `tools/koreader/fuzz.lua`: random taps, holds and swipes on home, setup and every layout of both games in the three languages, each run from nothing saved; it prints how to repeat each error (`SEED`, `ACTIONS`, `ONLY`).
- `tools/koreader/check_screensaver.lua`: checks when the cover replaces the sleep screen image (plugin on top, a dialog over it, another full-screen window, power off, other modes, after closing) and saves the resulting screen.
- `tools/koreader/check_rotation.lua` (cases in `rotation_cases.lua`), `check_awake.lua` and `check_sleep.lua` (cases in `sleep_cases.lua`, the table with its timers running): portrait, the awake state and nothing drawn while asleep.
- `KOREADER_DIR=<desktop KOReader> tools/koreader/readme_screens.sh`: the README screenshots, from `render_screens.lua` with a fixed date: English in `docs/screenshots` and Portuguese in `docs/screenshots/pt`.
- `KOREADER_DIR=<desktop KOReader> python3 -I tools/make_brand_art.py`: the icon and the README banner in `docs/brand/`, and `docs/social-preview.png`, the image for the GitHub repository settings, with Portuguese copies of the banner and the preview ending in `_pt` (for `README_pt.md` and posts in Portuguese, with the Portuguese screenshots), in the style of the other Beater Studios plugins: a sheet of paper with the table seen from above, and two of the README screenshots. Run `readme_screens.sh` first. Needs Pillow.
- `tools/make_assets.py`: draws the icon masks, coins, dice, the banner, the header and the sleep screen cover with Pillow, and reduces the logos to the screen's 16 grays.
- `tools/package.sh`, with `tools/package_lib.sh`: builds `dist/matkeeper.koplugin.zip` and its checksum, the same zip byte for byte on any machine, and checks that every file the code loads is in it.

The emulator checks run from the plugin folder with `KOREADER_DIR` pointing at the desktop KOReader, as `tools/koreader/run_headless.sh tools/koreader/<check>.lua`, before each release and after changing the screens. The CI does not have KOReader.
