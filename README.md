# Katoolingo Seventh-day Adventist Church Board Portal

A React + Vite + Firebase board workspace based on the supplied implementation plan.

## Included
- Google sign-in and board-access request workflow
- Admin, board-member and viewer roles
- Overview KPIs and recent activity
- Activities, Projects (USD), Missions, Leadership and Events workspaces
- Search, filtering, create, edit and delete records
- Admin member approval and role management
- Firestore security rules
- SDA emblem branding on sign-in and overview

## Requirements
- Node.js 20 or later
- A Firebase project with Authentication (Google provider) and Cloud Firestore enabled

## Setup
1. Extract the ZIP and open the folder in VS Code.
2. Open a terminal in the project folder and run:
   ```bash
   npm install
   ```
3. Copy `.env.example` to `.env` and enter your Firebase Web App config.
4. In Firebase Console, enable **Authentication → Sign-in method → Google** and create a **Cloud Firestore** database.
5. Publish `firestore.rules` to Firestore Rules.
6. Sign in with the intended first administrator account. In Firebase Console → Firestore, create `organizations/katoolingo/members/{AUTH_UID}` using that exact Authentication UID as the document ID, with fields: `uid` (string), `name` (string), `email` (string), `role` (string: `admin`), and `status` (string: `active`). This manual first-admin bootstrap prevents users from granting themselves administrator privileges.
7. Run:
   ```bash
   npm run dev
   ```
8. For a production build:
   ```bash
   npm run build
   ```

## Important security notes
- Do not deploy with Firestore test mode rules.
- Create the first administrator member document manually in Firestore as described above. Never expose a client-side admin bootstrap secret or allow users to self-assign roles.
- Only admins can approve users or change roles. Board members can create/update/delete governance records. Viewers can read records.
- The `leadership` collection contains public roster fields only. Do not store personal phone numbers or private email/contact details in it. Add a separately protected private-contacts collection and rules before implementing that feature.
- Firestore rules are the security boundary; client-side UI restrictions alone are not security.

## SDA logo
The portal first loads the official black Seventh-day Adventist symbol from the Adventist identity CDN. A locally bundled emblem-style SVG is used as a fallback if the official asset cannot load. For offline or strict brand-managed deployment, download the approved SVG from the [Adventist Identity Guidelines](https://www.adventist.design/downloads/logo/) and replace `public/sda-emblem.svg`.

## Android APK build

This repository is configured for a native Android wrapper using Capacitor.
The Android application uses the native Google sign-in provider, then exchanges
its Google credential with Firebase Authentication. The Firestore features and
security rules remain the same as the web portal.

### Requirements
- Node.js 20+
- Android Studio with Android SDK (API 23 or later), Android SDK Platform-Tools
  and a compatible JDK (Android Studio's bundled JDK is recommended)
- A Firebase project with Google sign-in and Firestore enabled

### Firebase Android setup
1. In Firebase Console, add an Android app with package ID
   `ug.org.katoolingo.churchboard`.
2. Download that Android app's `google-services.json` and place it in
   `android/app/google-services.json` after creating the Android platform below.
3. Add your Android SHA-1 and SHA-256 signing certificate fingerprints in
   Firebase Console. For local debug builds, Android Studio/Gradle can show the
   debug signing report with `gradlew signingReport`.
4. Keep the existing Web App configuration in `.env` as well. The web Firebase
   config is used by the React/Firestore client.

### Create and build the Android app
Run from this project directory:

```bash
npm install
npx cap add android
npm run android:sync
npx cap open android
```

In Android Studio, wait for Gradle sync, then select **Build → Build Bundle(s) /
APK(s) → Build APK(s)**. The debug APK is normally written to
`android/app/build/outputs/apk/debug/app-debug.apk`.

For a release APK, configure a private signing key in Android Studio and use
**Build → Generate Signed Bundle / APK**. Do not share the keystore or its
password. Test Google sign-in and all Firestore operations on a physical device
before distributing the release build.

### Important
The APK must be built after adding the Android Firebase app and its
`google-services.json`. The app cannot access live board data until the Firebase
Web configuration, Google provider, Firestore database, security rules, and
first administrator member document have all been configured. Do not use open
Firestore test rules in production.


## Build an APK using only an Android phone (GitHub Actions)

You do not need Android Studio or a PC. GitHub Actions can compile the APK in the cloud.

1. Create a GitHub account and a **private** repository. Upload the contents of this project folder to the repository (not the ZIP file itself).
2. In Firebase Console, create/choose a Firebase project, add a **Web app** and an **Android app** with package ID `ug.org.katoolingo.churchboard`. Enable Google as a sign-in provider and create Firestore.
3. Download the Android app's `google-services.json`. In Firebase Project settings, copy the Web app values for the six `VITE_FIREBASE_*` settings.
4. In the GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**. Add these secrets: `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_MESSAGING_SENDER_ID`, and `VITE_FIREBASE_APP_ID`.
5. Add one more secret named `GOOGLE_SERVICES_JSON`. Paste the entire contents of `google-services.json` as its value. Do not upload this file publicly.
6. Open the repository's **Actions** tab, select **Build Katoolingo Android APK**, tap **Run workflow**, and wait for the job to finish.
7. Open the completed workflow run, scroll to **Artifacts**, and download `Katoolingo-Church-Board-APK`. Extract the downloaded artifact ZIP and tap `app-debug.apk` to install it. Android may ask you to allow installation from that browser or file manager.

The workflow builds a debug APK for testing. It is not a Play Store release-signed APK. The live portal still requires the Firebase setup above, published `firestore.rules`, and the first administrator member document described earlier in this README. Add the SHA-1/SHA-256 fingerprints of the debug signing certificate to the Firebase Android app if Google sign-in requests it; the Actions log's Gradle signing report can be used to obtain them by adding `./gradlew signingReport` as a temporary workflow step.
