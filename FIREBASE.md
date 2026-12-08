# Shared save (Firebase)

The app can mirror groups, players, decks and games to Cloud Firestore, so a group of friends shares
the same data without accounts. Access works with a secret group code:

- Data lives under `gruppi/{code}/voci/{kind}-{id}` (`p` players, `g` groups, `m` games), one document per
  entity with the fields `data` (the entity as JSON), `del` (tombstone) and `u` (server time of the write).
- The code is 24 random characters (about 120 bits), created in the app under Impostazioni → Salvataggio condiviso.
  Whoever knows it can read and write that group's data. `firestore.rules` denies listing `/gruppi`, collection-group
  queries and deletes, and only accepts the expected fields with the server time.
- The app talks to the Firestore REST API with `fetch`, so there is no SDK to load. Settings, the game in progress and
  the last used group stay on each device.

## Online backups

Snapshots of all players, groups and games are kept with the same group code:

- `gruppi/{code}/backup/{id}` holds the metadata: `k` kind (`d` daily, `m` manual, `x` before a deletion,
  `r` before a restore), `n` number of parts, `z` gzip on/off, `h` hash of the snapshot, `np`/`ng`/`nm` counts,
  `u` server time.
- `gruppi/{code}/backupParti/{id}-{n}` holds the snapshot JSON (gzip + base64), split into parts of at most 800 KB
  to stay under the 1 MiB document limit. Metadata and parts are written in a single atomic commit.
- The rules make backups create-only: they can be neither overwritten nor deleted, by the app or by anyone else.
- The app makes one automatic backup per day (first sync of the day, skipped if nothing changed since the last
  backup), one right before every confirmed deletion and one before every restore. Restoring replaces players,
  groups and games on every connected device.
- Backups are never removed, so storage grows slowly over time (a compressed snapshot is usually tens of KB).
  The Spark plan includes 1 GiB.

## Setup

1. In the [Firebase console](https://console.firebase.google.com/) create a project. Google Analytics is not needed.
   Keep the free Spark plan: without a billing account nothing can be charged.
2. Build → Firestore Database → Create database. Pick a location (e.g. `eur3` or `europe-west8`) and start in
   production mode.
3. In the Rules tab of Firestore, replace the content with `firestore.rules` from this repository and publish.
4. Project settings (gear icon) → General → Your apps → add a Web app (`</>`). No hosting needed. From the config
   it shows, copy `projectId` and `apiKey` into the `FIREBASE` constant in `index.html`. Both values are public by
   design: the protection comes from the rules and the group code.

When the rules change, paste `firestore.rules` again in the console.

## Notes

- Anyone with the project id could write data under a new code of their own (not read yours). The rules cap each
  document at 200 KB, and on the Spark plan the daily free quota is a hard limit.
- On a conflict (the same player edited on two devices before syncing) the device that syncs last wins.
