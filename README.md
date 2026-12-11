# MY POINT GAME

Prototype v0.2 with Google sign-in and per-user game progress using Firebase Authentication and Cloud Firestore.

## Firebase setup

1. Open https://console.firebase.google.com/ and create a Firebase project.
2. Add a Web App in Project settings and copy its Firebase config.
3. In Authentication > Sign-in method, enable **Google**.
4. In Authentication > Settings > Authorized domains, add your Vercel domain (for example, `your-project.vercel.app`).
5. Create a Cloud Firestore database.
6. Open `index.html` and replace the four placeholder values in `firebaseConfig`: `apiKey`, `authDomain`, `projectId`, and `appId`.
7. Publish the rules from `firestore.rules` in Firestore > Rules.
8. Commit and deploy the updated project on Vercel.

## Important prototype limitations

- The app stores each player's demo points and hero levels in a Firestore document keyed by their Firebase UID.
- Google sign-in and account-specific save/load require your own Firebase project configuration. The repository cannot create or authorize that project on your behalf.
- Demo point top-ups are intentionally free for testing. Do not treat points as cash or enable real payments/withdrawals yet.
- The current client-side Firestore rules protect each user's document from other users, but they do **not** prevent a user from modifying their own point balance through browser tools. Before selling points or allowing prizes/cash-out, move all balance changes to trusted server-side code with strict validation and transaction logging.
