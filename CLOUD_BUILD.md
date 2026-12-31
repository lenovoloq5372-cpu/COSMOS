# Build COSMOS without installing Android Studio

This repository includes `.github/workflows/build-apk.yml` for a cloud build using GitHub Actions.

1. Create a GitHub account and a new repository (private is recommended for a personal app).
2. Extract this project ZIP on your computer.
3. Upload the *contents* of the `COSMOS` folder to the repository root, including the hidden `.github` folder. GitHub's web upload may not show hidden folders; if so, create `.github/workflows/build-apk.yml` in GitHub and paste the workflow from this project.
4. Open the repository's **Actions** tab.
5. Select **Build COSMOS APK** and press **Run workflow** (or push to `main`).
6. Wait for the workflow to finish. If it fails, open the failed job and read the first Gradle error; the source project has not yet been verified by a complete Android build.
7. On a successful run, open that workflow run, scroll to **Artifacts**, and download `cosmos-debug-apk`.
8. Extract the artifact ZIP. It contains `app-debug.apk`.
9. Transfer `app-debug.apk` to the Android phone and open it. If Android asks, allow your file manager/browser to **Install unknown apps**, then install.

The workflow builds with Java 17 and Gradle 9.6.0 on a GitHub-hosted Linux runner. Android SDK components are provisioned by the hosted runner; Android Studio is not installed on your PC. You still need internet access to upload source and download the APK. A debug APK is for testing, not Play Store release.
