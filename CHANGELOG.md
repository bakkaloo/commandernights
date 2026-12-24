# Changelog

## Unreleased

## v0.8.2 — 2026-12-24

### Added
- In 2v2, the two players of a team can swap places during a game: tap ⇄ next to the team in "Posti e disposizione" (game menu). Life, commander damage, tax and counters stay with each player. Dragging ≡ still swaps the two teams' sides.

### Changed
- In 2v2, the table map in the game setup and in "Posti e disposizione" now shows where each of the four players sits (1 to 4), not only the side of each team.

## v0.8.1 — 2026-12-24

### Added
- The phone's back button (or back gesture) now works like the arrow at the top left: it returns to the previous page instead of leaving the app. It also closes the open window (game menu, "Consulta", player's details, confirmations…) and, from the table with nothing open, goes back to the home screen: the game stays saved and "Riprendi" reopens it. With nothing left to close, it leaves the app as before.

## v0.8.0 — 2026-12-24

### Added
- Game history for each deck: tap a deck in "Win rate per mazzo" or in a player's profile to open its page, with the commander's art, the win rate, the results of the last 20 games at a glance (V, place, S or =), the longest winning streak, the average place and every game grouped by month, showing the opponents' commanders and who won. Tap a game for its details. From a group it counts that group's games, from a profile all of them; decks deleted afterwards can be opened too from the group.

## v0.7.0 — 2026-12-23

### Added
- "Win rate per mazzo" tab in each group, next to the leaderboard: every player's win rate, overall and split by the deck they played, with games, wins and draws for each deck. It follows the format filter (Tutte, 1v1, TCT, 2v2), includes all games already saved, and still lists decks deleted afterwards. Tap a player to open their profile.

## v0.6.0 — 2026-12-08

### Fixed
- A game whose group was deleted while it was in progress (from the Gruppi tab, or by another device through the shared save) no longer ends up in no group, missing from every group's history but still counted in the overall leaderboard. At the end of the game the app now asks which group to save it in, or lets you create a new one; the "Partita in corso" card says the group was deleted.
- "Importa backup" no longer replaces the game in progress (or brings back an old one saved in the file) nor this device's settings: only groups, players and saved games come from the file, and the confirmation says so.
- The history of a group no longer breaks if the shared save brings a 2v2 game with no winner (e.g. written by another version of the app).

### Added
- Tied places at the end of a game: players knocked out at the same moment (e.g. two at 0 life in the same combat) can finish at the same place with the new "=" button in "Ordine di arrivo", and split the points of the places they cover (3rd and 4th of 4 together: 0.5 each). If the last players standing go out together, it's a draw between them, as in the rules (104.4a), while the others keep their places. Points with decimals are shown as "0,5" in the leaderboards, and the history shows tied places as "3° =".
- Change seats and table layout during a game: "Posti e disposizione" in the game menu works like the game setup. Drag ≡ to change the turn order (in 2v2, to swap the two teams' sides) and pick another layout; the table updates right away, and life, commander damage, tax and counters stay with each player.
- Change a player's commander during a game: "Cambia comandante" in the player's details lets you pick another of their decks, search a new commander (a registered player gets it as a new deck) or play without one. Tax and commander damage already marked carry over to the new commander; if the new deck has fewer commanders (e.g. from partners to one), you're asked before the removed one's damage and tax are cleared. The saved game records the new deck.

### Changed
- The suggested starting life is now 40 for TCT and 40 per team for 2v2 (1 contro 1 stays at 30). This applies to new devices and to devices updating from a version before 0.5.1; devices that already have 0.5.1 keep the values they show in Impostazioni, where they can be changed.
- The game menu (the round button in the middle of the table) now opens as a panel over the table like "Consulta": ↻ turns it toward any side of the table and it reopens facing the same side, ✕ (or a tap outside) closes it. Every other window opened during a game (Posti e disposizione, Chi inizia, Ordine di arrivo, confirmations, the commander choice…) opens the same way, with its own ↻ and ✕. The menu, "Consulta" and all these windows share one rotation: turn any of them and the others open facing the same side; dragging the seats works whichever way the panel is turned. Outside a game, windows still slide up from the bottom.
- "Tutti contro tutti" (and "Tutti c. tutti") is now shortened to "TCT" everywhere in the app: format choice, game menu title, history, group leaderboard filter, leaderboard notes and settings.
- Commander damage taken, in a player's details, now looks like the life counter on the table: − and + at the sides and, in the middle, a larger image of the commander with its name and the damage in big numbers. The box turns red at the lethal threshold.
- The "togli anche vita" checkbox, the rule notes and the commander tax paragraph are gone from a player's details. Everything about commander damage is now in its own "Danno da comandante" card in Impostazioni: the rule (903.10a, partners counted separately), the threshold, whether it also removes life (with why: it is combat damage) and how it counts in 2v2.
- In a player's details during a game, poison stays always visible with its lethal threshold (10, or 15 per team in 2v2) and turns red when reached; energy, experience, rad, speed and the Ring's temptations are grouped under "Altri segnalini", which shows how many are in use and opens by itself when one is.
- In the game menu, "Dadi" is replaced by "Chi inizia": it shows who won the roll for who starts and everyone's d20, and "Mostra sul tavolo" shows the result on the panels again. If the roll was skipped at the start, you can do it from here. The result stays saved with the game in progress, also after leaving and resuming it.
- Card search and keywords moved into the game: "Consulta carte e parole chiave" in the game menu opens a panel over the table with two tabs, "Carte" (Scryfall search, Oracle text, legality and rulings) and "Parole chiave". The game stays as it is underneath. ↻ turns the panel toward any side of the table, and reopening it brings back the last search, card and tab.

### Removed
- The "Carte" and "Regole" tabs at the bottom of the app. Card search and keywords are now in the game menu (see above); the rules summaries (Commander, Two-Headed Giant, counters, state-based actions, turn structure) are gone, including the note on the group's 2v2 house rules.
- Monarca, Iniziativa and Benedizione della città are gone from each player's details, together with their ♛ ◆ ✦ marks on the panels.
- "Minaccia" (the target marking a player as the threat) and "Infamata" (recording the annoying cards someone drew) are gone from the game menu, from the game history and from player profiles, together with the "infamate" stat and the "Carte infami più tirate" list. The general dice (D4–D20) are gone too.

## v0.5.1 — 2026-12-08

### Changed
- The suggested starting life is now 30 in every mode (1 contro 1, Tutti contro tutti and 2v2 per team). In Impostazioni each value shows the reference one in brackets: 40 from the Commander rules (20 in Duel Commander) for 1 contro 1, 40 for Tutti contro tutti, and 60 per team for 2v2, as used at official Two-Headed Giant Commander events. Devices still on the old suggested values switch to 30; a value someone had changed stays as it was.
- The commander damage threshold is now automatic by default: half of the starting life chosen for the game, plus 1 (16 with 30 life, 21 with 40). The new game screen shows the threshold for the life you picked. In Impostazioni you can turn "Automatica" off and set a fixed number as before.

### Fixed
- Rotating the screen during a game (especially on iPad) no longer leaves the player panels out of place and overlapping, with + and − buttons that could not be pressed: the table now always redraws at the new screen size once the rotation is over. Windows already open, like a player's details, also adapt to the new orientation.

## v0.5.0 — 2026-12-08

### Added
- Shared save without accounts: in Impostazioni → "Salvataggio condiviso" you create a group code and send it to your friends with "Invita amici" (link or code). Every device connected to the same code sees and edits the same groups, players, decks and games, and changes arrive within a minute or right away with "Sincronizza ora". Without the code nobody can access the data. Settings and the game in progress stay on each device. When a device that already has data joins, you choose whether to merge it with the shared data or replace it. Works offline: changes are sent when the connection comes back.
- Online backups of the shared save: in Impostazioni → "Salvataggio condiviso" → "Backup online e ripristino" you see the backups saved with the group code and can restore any of them. The app makes one every day, one right before every deletion (so a group, player or game deleted by mistake can always be brought back) and one before every restore, so a restore can be undone too. "Crea backup ora" makes one on demand. Backups can't be changed or deleted by anyone.

### Changed
- With the shared save on, "Cancella tutti i dati" disconnects the device first and leaves the shared data online untouched. Importing a backup replaces the shared data too, and the confirmation says so.
- The "Backup" card in Impostazioni is now called "Backup su file", to tell it apart from the online backups.

## v0.4.1 — 2026-12-08

### Fixed
- The life counter no longer gets stuck adding or removing life on its own after a long press. It happened when a second finger (or a palm) touched the same + or − button while it was held: now the counting always stops when you lift your finger, when the app goes to the background, and in any case after about 20 seconds of holding.

### Changed
- The + and − buttons on the life counter are easier to see: they now sit on a round dark badge with a white sign centered inside it, readable on every player color and on bright commander art.
- The commander tax is now on each player's panel instead of the player menu: next to the commander name there is a "Tassa" box showing the extra cost for the next cast (+0, +2, +4…). Tap it every time you cast the commander from the command zone; hold it to remove a cast marked by mistake. With partners there is one box per commander, labelled with its name. The player menu explains where the tax went.

## v0.4.0 — 2026-11-21

### Added
- In 2v2 the "Posti a caso" button becomes "Sorteggia squadre": the four players are drawn into two new random teams with a short animation, where the names shake in the "urn" and are drawn one at a time into team A and team B. "Rimescola" draws again. If the device is set to reduce motion, the result is shown right away.
- At the top of the "Parole chiave" column, a link to the Italian Magic wiki for the keywords that are not in the list.

### Changed
- With 5 players in the "Tutto intorno" layout, the two players in the left column now sit at the short sides: the top one faces the top edge and the bottom one faces the bottom edge, so the table has two players at each short side and one on the right.

### Fixed
- The page no longer jumps back to the top after choosing something (format, group, life, number of players, layout, a player or deck, a filter, a setting): it stays where it was. Opening another page still starts from the top, and going back with "‹" returns to where you were on the previous page.
- In the player details during a game and in the finishing order sheet, tapping a button no longer moves the sheet's scroll position. — 2026-11-21

### Fixed
- Publishing a new version to the website works again: the v0.3.0 deploy stopped because the publishing step could not find the built app. The changes listed under v0.3.0 reach the app with this version.

## v0.3.0 — 2026-11-21

### Added
- When creating a game you now choose how the players sit around the table: "Fronte a fronte" (half on each short side), "Tutto intorno" (one per short side, the others on the long sides) or "Ai lati" (on the long sides). Every life total faces the player sitting on that side. Each option shows a small preview of the board, and only the layouts that fit the number of players are offered. The last choice is remembered for the next game.
- New "Ordine dei giocatori" in the game setup: a small map shows the numbered seats, clockwise like the turn order, and the number next to each player is their seat. Drag a player by the ≡ handle to change the order, or use "Posti a caso" to shuffle the seats. In 2v2, dragging a player into the other team's box moves them to that team.
- New "Parole chiave" column in the Rules page: the most used keyword abilities and keyword actions with their Italian name as printed on cards, the English name (to recognize them on English cards), the rule number and the reminder text printed on Italian cards. The few keywords without a printed reminder text have a short summary, marked "riassunto". It has a search box that works with Italian and English names. On tablets it sits next to the rules, on phones you switch between "Regole" and "Parole chiave".

### Removed
- The "Orientamento dei pannelli" setting and the "Tutti dritti" orientation: panels always face the players around the table. Games and settings that used another orientation switch to "Ai lati".
- The link to the judge (a private Claude project the rest of the group could not open) from the Rules page, and the mention of it in the card search.

## v0.2.1 — 2026-11-17

### Fixed
- On iPhone and iPad (iOS 27) the app installed on the Home Screen no longer has a blurred band coming down from the status bar over the top of the screen. The app now starts below the status bar. To get the fix, remove the app from the Home Screen and add it again from Safari.

## v0.2.0 — 2026-11-17

### Changed
- The release script now updates the changelog and waits for a check: press Enter to commit, tag and push, or "n" to cancel and restore the changelog. Pushing is the default; use `--no-push` to skip it.
- Better readability and easier taps on tablets such as the iPad: larger text and buttons on big screens, and on the game board the names, chips and warnings grow with the panel size.
- New drawn icons for the bottom tabs, the back button, Settings and the "›" arrows in player, group and seat lists, which look the same on every device (some text symbols showed up tiny or odd on iOS).
- Small text (tags, rules references, table headers, stats) is a bit larger everywhere, and the − / + buttons, steppers and counters are at least 44 px, as Apple recommends.
- On the game board, player names no longer end up under the round menu button, and the − / + signs are more visible.

### Fixed
- The offline image cache no longer grows without limit: only commander art is kept (up to 300 images, oldest removed first) and it takes far less storage space. Card searches are no longer stored offline; card rulings are (up to 50). Existing caches are cleared once after the update.
- Imported backups are now checked: invalid colors, ids, image links and numbers are corrected or removed, so a tampered backup file can no longer run code in the app. A damaged file is rejected before asking for confirmation.
- Card searches now tell apart "no results", too many requests in a row, Scryfall being unavailable and no connection, instead of always showing "Nessuna carta trovata".

## v0.1.2 — 2026-11-16

### Added
- The current app version is shown at the bottom of the Settings page.

## v0.1.1 — 2026-11-16

### Changed
- Deploy workflow updated to the Node 24 versions of the GitHub Pages actions.

## v0.1.0 — 2026-11-16

### Fixed
- Long-press on the life counter no longer keeps changing life after the finger is released.

### Added
- `TODO.md` with planned improvements.
- GitHub Actions workflow that deploys to GitHub Pages only on `v*` release tags.
- `scripts/release.mjs` to bump the version (`--patch` / `--minor` / `--major`), update this changelog and tag the release.
- `CLAUDE.md` with project conventions.
