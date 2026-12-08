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
