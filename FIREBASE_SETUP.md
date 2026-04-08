# Firebase setup

1. Create a Firebase project and register a web app.
2. Enable Cloud Firestore in the Firebase console.
3. In your app, paste the Firebase web app config JSON into the **Firebase Cloud Sync** box.
4. Click **Save Config** and then **Connect Firebase**.
5. Use **Save Tournament to Firebase** and **Load Tournament from Firebase**.

This build stores:
- current tournament: `appState/currentTournament`
- archived tournaments: `tournaments/{archiveId}`
- Hot Dog Shop season: `seriesSeasons/hotdogshop-2026`

You can also optionally paste your config into `firebase-config.js`, but the in-app config box is easier.
