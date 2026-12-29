# Simple Notes Android App

A tiny notes app made with HTML, CSS and JavaScript. Notes are saved locally on the device using `localStorage`.

## Build an APK using GitHub

1. Create a new GitHub repository.
2. Upload all files and folders from this project (including the hidden `.github` folder).
3. Push the files to the `main` or `master` branch.
4. Open the repository on GitHub and select **Actions**.
5. Open the **Build Android APK** workflow and wait for it to finish.
6. Open the completed workflow run. Under **Artifacts**, download `simple-notes-debug-apk`.
7. Extract the ZIP file. It contains `app-debug.apk`, which you can install on an Android phone.

You can also run the workflow manually from **Actions** using **Run workflow**.

## Build locally (optional)

Install Node.js 20, Java 17, Android Studio and the Android SDK, then run:

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

This workflow creates a **debug APK** for testing. A Play Store release needs a separately signed release build.
