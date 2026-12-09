# Changelog

## [1.1.14] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.1.13] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.1.12] - 2026-12-09

### Fixed
- A story can no longer write into its static memory, which the Z-machine
  standard keeps read-only: a write there (a global variable whose slot lies
  past the start of static memory, storew, storeb, copy_table and the other
  table writes) stops the story with an error. Checked against 12 real
  stories, which all still play, with no measurable slowdown.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.1.11] - 2026-12-09

### Fixed
- A damaged or crafted story file can no longer read or write memory outside
  the story (which could crash KOReader): a story whose header points outside
  the file is refused with a message when it opens, and a bad address met
  while playing (jump, object, property, table, dictionary) stops the story
  with an error instead. A damaged save file is refused instead of raising.
- A story stuck in a loop no longer freezes the reader for minutes: the story
  runs in one-second slices with KOReader free in between, the status line
  says "The story is running…", and after a few seconds a dialog offers to
  stop it.
- Sleep pauses the game's timers and play time, as in the other games.

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.


## [1.1.10] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.1.9] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.1.8] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action (timer tick, computer's
  move, card flip) no longer runs once the game is closed or a new game has
  started, and the game is saved a few seconds after a move instead of after
  every one, and at once on close, suspend or power-off.

## [1.1.7] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.1.6] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.1.5] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.1.4] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.1.3] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.1.2] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.1.1] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.1.0] - 2026-11-02

### Added
- Multiplayer mode: also listed as "Text Adventures · multiplayer" under
  Tools → Games → Party & quiz, and switchable in the game (menu → Mode).
  One player is the Commander — the status line shows who, and the keyboard
  asks "Alice, type a command" — and command passes to the next player after
  every command, or every 2, 3 or 5 commands (Commander changes); Next
  commander passes it by hand. Text is larger by default (26) for reading
  across a table. The table's story, autosave and font size are kept apart
  from the solo ones.
- Font sizes 32 and 36.
- Separate multiplayer help (Rules opens the help of the mode played, with
  a button to read the other mode's).

## [1.0.1] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.0.0] - 2026-10-30

### Added
- First release: a Z-machine interpreter (versions 3, 4, 5, 7, 8) in pure Lua, passing the CZECH and
  Praxix compliance suites.
- Library of stories found in `koreader/data/textadventure/` and the plugin's `stories/` folder:
  plain Z-code files and Blorb files (title from their iFiction metadata), "in progress" marker,
  and a help screen explaining where to get stories when the library is empty.
- Reading screen: paged transcript (tap zones, swipes, page keys), status line / upper window as a
  fixed header, shortcut buttons for common commands in the story's language (English or French),
  keyboard input with history, "Repeat", single-key mode for menus, font size setting.
- Automatic save after every turn and on close, resumed on open; SAVE/RESTORE in Quetzal format;
  multi-level UNDO.
- "Where to find stories": a curated list of free English and French stories with their IF Archive
  files, from the library menu and the empty library.
- Interface in English, French, Spanish and German.
