SOURAV MUSIC — Android cloud-build package

IMPORTANT
This ZIP is Android-ready source plus a GitHub Actions cloud-build workflow. It is NOT a compiled APK yet. The APK is created by GitHub's free Actions runner after you upload this project to your own GitHub repository and run the workflow. No PC is required; you can do these steps in Chrome on Android. GitHub usage limits and policies apply, and free minutes are not unlimited.

BUILD THE APK USING ONLY YOUR ANDROID PHONE
1. Download this ZIP and extract it with ZArchiver.
2. In Chrome, open https://github.com and sign in or create a free account.
3. Create a new repository named sourav-music. Choose Public if you want to use GitHub Free Actions without private-repository minute limits; do not upload private/personal files.
4. In the repository, use Add file > Upload files. Upload the CONTENTS of this extracted folder, including the hidden .github folder and its workflows/build-android.yml file. If GitHub mobile web hides dot-folders or upload is difficult, use GitHub Desktop on a computer later, or GitHub's web editor to create .github/workflows/build-android.yml manually.
5. Open the Actions tab. If asked, enable workflows.
6. Select “Build SOURAV MUSIC APK” > Run workflow > Run workflow.
7. Wait for the run to finish successfully. Open that run and download the artifact named sourav-music-debug-apk.
8. Extract the artifact ZIP. Install app-debug.apk. Android may ask you to allow installing unknown apps for the browser/files app you used. Only install APKs you built from source you trust.

WHAT THIS BUILD IS
- A Capacitor Android wrapper around the included web app.
- Mood and language browsing UI; Bengali, Hindi and Bhojpuri are emphasized.
- Internet Archive discovery where the existing app supports it; catalogue availability varies and it is NOT a full commercial hit-song catalogue.
- Local audio file selection and playback; persistent file-library management, robust background playback, and guaranteed offline retention are not yet implemented.
- No paid API subscription is included.

MUSIC RIGHTS AND DOWNLOADS
This app does not provide unauthorized downloads of Spotify/JioSaavn/YouTube or other commercial catalogues. A song may be downloaded/exported only where its owner/provider explicitly permits it. Listening availability does not automatically grant MP3 download or redistribution rights. The app cannot promise every latest Bollywood, Bengali, Bhojpuri or other Indian commercial song for free.

NOTES
- The generated APK from this workflow is a debug APK for personal testing, not a Play Store release build.
- GitHub Actions may require enabling Actions for the repository. Public repositories generally have free standard-runner usage, subject to GitHub's current terms and fair-use limits.
- No backend hosting is configured by this project.
