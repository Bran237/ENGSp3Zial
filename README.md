# ENGZPEZIAL — Stage 5 release candidate

A Spanish-interface English learning PWA for families. No build step. The four JSON files contain 1,200 learning chunks. Start with local profiles before enabling cloud accounts.

## 1. Publish the website (free GitHub Pages)
1. Extract the ZIP on a computer or in the Files app. Open the extracted folder.
2. Sign in at https://github.com and create a public repository named ENGZPEZIAL. Do not upload personal progress exports, passwords or service-account keys.
3. Choose Add file > Upload files. Upload the contents of this folder, not the enclosing folder. Keep `data/` intact. Commit to `main`.
4. Open Settings > Pages. Under Build and deployment select Deploy from a branch, `main`, `/ (root)`, then Save.
5. Wait for deployment. Open `https://YOUR-USERNAME.github.io/ENGZPEZIAL/`. If it returns 404, check the Pages deployment and that index.html is at the repository root.
6. Create a local learner profile with a nickname and four-digit PIN, choose tracks, and complete placement. The default goal is 60 minutes. Do not open index.html directly as a file; fetch and service workers require a web server.

## 2. Configure Firebase (optional for local learning, required for remote administration)
1. Open https://console.firebase.google.com/ and create a project. Analytics is optional. The free Spark plan is intended for small usage; check current quotas and pricing before enabling paid services.
2. In Project settings > General, add a Web app (</> icon). Copy the Firebase configuration object. In `firebase-config.js`, replace `null` with that object. Keep the `export const config =` declaration. Choose a familyId such as `my-family` and use the same ID in the database paths below. Web config is public by design; security depends on authentication and rules. Never include a service-account private key.
3. In Authentication > Sign-in method enable Email/Password. Under Settings > Authorized domains add your GitHub Pages hostname (e.g. `your-username.github.io`, without the path) if necessary.
4. Under Authentication > Users, add one account for the administrator and one per learner. Use distinct strong passwords. Copy each user's UID. Use accounts you are authorized to manage; avoid collecting unnecessary personal information from minors.
5. In Firestore Database create a database in production mode. Select an appropriate region. In Rules, replace the existing rules with the contents of `firestore.rules` and publish. Never use unrestricted test-mode rules.
6. In Firestore Data create collection `families`, document with your chosen familyId, then subcollection `members`. Create a document for each authentication UID (not email). Fields: `role` (string, `admin` or `learner`), `name` (string nickname), `goals` (array of strings, e.g. `core`, `school`). The administrator role is assigned only through the console. No learner may edit membership from the app.
7. Commit the updated firebase-config.js to GitHub. Wait for deployment. If an older cached version remains, close all app tabs and reopen; clear site data only after exporting local progress, since clearing it deletes local profiles.
8. Open Cuenta familiar en línea and sign in with the administrator account. On another device sign in as a learner and choose a local PIN. Complete a session and wait for synchronization. Verify the dashboard shows the learner. Assign homework and test a submission.

## 3. Daily use and offline installation
On iPhone use Safari > Share > Add to Home Screen. On Android use Chrome's Install app or Add to Home screen menu. Load the app online first and wait for caching. Local profiles and lesson data are designed to work offline; test airplane mode before relying on it. Audio depends on installed voices; speech recognition may need internet and may transmit audio to the browser provider. The app does not store recordings. Use the typed fallback if needed.

A PIN is only a local convenience lock, not secure authentication. Use a device lock and separate browser profiles on shared devices. Export local progress from the login screen before clearing data. Exports contain learning history and nicknames; keep them private. There is no automatic import or merge. Cloud accounts and standalone local profiles are separate. Use one device per learner. Version checks reject stale cloud writes; a conflict preserves the local copy until you explicitly choose the cloud version on sign-in. Export first. Offline local changes can sync after reconnecting and signing in with the same account, provided the cloud version has not changed.

## 4. Test before family use
Run `npm test` with Node.js installed (no dependencies needed). Run `node --check app.js` and similarly for other JS files. For local browser testing run `python -m http.server 8000` in this folder and open http://localhost:8000.

Manual acceptance checklist:
- Create two profiles, verify PIN rejection and separate progress; complete placement.
- Try recall, audio choices, dictation, tiles, fill, dialogue, grammar, speaking fallback and writing. Check hints and retry behavior.
- Finish a session; check minutes, accuracy, review dates and weekly assessment. Leave the tab hidden and verify time stops.
- Reload offline after service worker activation; complete an exercise and reload again to verify persistence.
- With test Firebase accounts verify admin access, learner denial of other learners' progress and membership writes, homework targeting, and submissions. Test unauthenticated access denial. Use the Firebase Rules simulator or emulator before real data.
- Test two devices on the same account: a stale write must be rejected, not silently overwrite the newer version. Test reconnection and sign-out.
- Check iPhone and Android audio, microphone permission, installation and offline behavior.

## 5. Release limitations
This is a release candidate, not a certified production deployment. Automated tests cover content counts, scheduler and metrics; browser, Firebase rules, authentication and physical-device behavior require further verification. Placement and weekly difficulty are heuristic, not official CEFR certification. Dialogues are limited and known-word coverage is not validated. Vocabulary translations and examples need bilingual editorial review. Homework completion remains self-reported. Badges indicate vocabulary retention, not proven real-world competence. Optional family leaderboard and full profile migration are not implemented. Cloud writes use versioned whole-profile snapshots, not automatic multi-device merging. Progress and study time are client-reported and not tamper-proof. Firestore documents have size limits; a long-running profile may eventually require a per-item storage design. Do not treat construction or food vocabulary as a substitute for required workplace safety training.
