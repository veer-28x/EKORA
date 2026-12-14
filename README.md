# EKORA — fresh Android + GitHub Pages project

## Included
- `index.html`: GitHub Pages app entry point.
- `app/src/main/assets/index.html`: same app for Android WebView.
- Firebase Email/Password Auth, Firestore, Storage client setup.
- Firestore and Storage security rules.
- GitHub Actions workflow to build a debug APK.

## Firebase setup (existing project `ekora-38904`)
1. In Firebase Authentication, enable Email/Password.
2. Authentication → Settings → Authorized domains: add the GitHub Pages host `veer-28x.github.io` (or your actual GitHub Pages host).
3. Create/enable Firestore Database. Publish `firestore.rules`.
4. Create/enable Firebase Storage. Publish `storage.rules`. Confirm the bucket shown in Firebase Console matches `ekora-38904.firebasestorage.app`; if Firebase Console shows a different bucket, update `storageBucket` in both HTML files to that exact bucket.
5. Register the web app and confirm the config in both HTML files matches Firebase Project Settings.

## GitHub setup
Upload the CONTENTS of this folder to the repository root (not the containing folder). Enable GitHub Pages from `main` / root if you want the website. The Actions workflow builds a debug APK; download it from the successful workflow run's Artifacts.

## Pairing design
Invite refresh revokes the previous locally remembered unused invite. Join creates the couple document, updates both user profiles, and marks the invite used in one Firestore batch. The rules use `getAfter()` to validate the atomic operation. Test with two real accounts after publishing rules.

## Important limits
- Firebase web API key is public client configuration; it is not a server secret. Restrict it in Google Cloud API restrictions if applicable, but do not break Firebase Auth/Firestore/Storage APIs. Never place service-account private keys in this repository.
- Photo/video upload requires Firebase Storage to be enabled and a billing plan supported by the bucket configuration. Check current Firebase console plan/bucket requirements before relying on uploads.
- This is not a production-audited security system. Test Auth, pairing, Firestore, Storage, and APK on two devices before storing private content.
- Anniversary defaults to 27 May 2026; the connected couple can save a different shared date.
