# Vega custom Android interface — build guide

## What changed

- Added an Android home header with Vega branding, a provider drawer button, and a search field.
- Restyled the hero banner as a compact rounded cinematic card and left-aligned its content on Android phones.
- Added a green accent marker to catalogue section headings.
- Changed defaults for fresh installs to a light sage/mint look with an emerald accent and ambient colour treatment. Existing saved appearance preferences are not overwritten.
- Added a GitHub Actions workflow that builds an installable Android APK using the existing `preview` EAS profile.

## Upload this project to GitHub using an Android phone

1. Install **Termux** from its official F-Droid or GitHub distribution.
2. Extract this ZIP with ZArchiver or another archive manager. Keep the extracted folder named `vega-app-main`.
3. In Termux, go to the extracted folder. Example (adjust the path if you extracted somewhere else):

```sh
termux-setup-storage
pkg update
pkg install git
cd ~/storage/shared/Download/vega-app-main
```

4. Create an empty repository on GitHub in your browser. Do not initialize it with a README or license.
5. In Termux, replace `YOUR_USERNAME` with your GitHub username and run:

```sh
git init
git add .
git commit -m "Customize Vega Android interface"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

6. GitHub may ask you to authenticate. Use a Personal Access Token when Git asks for a password; never put the token in this repository or share it.

## Enable automatic APK builds

This repository contains `.github/workflows/build-android-apk.yml`. It builds an APK whenever you push to `main`, or when you manually run the workflow. It uses Expo Application Services (EAS), so you need a free Expo account as well as GitHub.

1. Sign in at https://expo.dev and create an access token in your account settings.
2. In your GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**.
3. Set the secret name to `EXPO_TOKEN` and paste your Expo access token as its value. Do not commit this token to a file.
4. Open the repository's **Actions** tab. Select **Build Android APK** and tap **Run workflow** (or push a new commit to `main`).
5. Wait for the workflow to finish successfully. Open that workflow run, scroll to **Artifacts**, and download **Vega-Android-APK**. Extract the downloaded artifact ZIP to get `Vega-Android.apk`.
6. On your phone, open the APK and approve Android's install-from-this-source prompt if asked.

The workflow uses the existing `preview` profile in `eas.json`, which is configured to produce an APK for direct installation. Google Play publishing normally uses an AAB instead; this APK is for testing/installing directly.

## Important notes

- GitHub stores your source code and runs the workflow; Expo EAS performs the Android cloud build.
- The first build may take several minutes and may ask EAS to create/manage Android signing credentials.
- This is a UI customization of the supplied Vega source. Review the upstream license and third-party provider/content rights before distributing a modified build.
- The project may still need fixes if its native dependencies or remote build environment have changed; a successful GitHub upload alone does not prove the APK built.
