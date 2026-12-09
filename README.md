# Trip Cost App — GitHub Setup

You can run **Trip Cost** on your phone using GitHub in two ways:

## Option 1: Free Web App via GitHub Pages (Fastest)
1. Create a new repository on GitHub and upload all files from this folder (make sure `index.html` is in the root).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (and `/ (root)`), and click **Save**.
4. Open your `https://<username>.github.io/<repo>/` link on your phone and tap **Add to Home Screen** in Chrome or Safari.

## Option 2: Build an Android `.apk` with GitHub Actions (No PC Tools Needed)
1. Upload all files (including `.github/workflows/build-apk.yml`) to your GitHub repository.
2. Open the **Actions** tab in your repository and wait for **Build Android APK** to finish.
3. Click the completed run and download **trip-cost-debug-apk** (`app-debug.apk`) to install on your Android phone.
