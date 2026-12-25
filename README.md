# VibeVerse

VibeVerse is a mobile-friendly social and gaming app demo. The current version stores demo profiles, posts, and sessions in the visitor's browser; these are not shared between devices. It does not collect live location data.

## Live site

After the first GitHub Actions deployment completes, the app will be available over HTTPS at:

<https://zayrfour-creator.github.io/VibeVerse/>

For the first deployment, open **Settings → Pages** and choose **GitHub Actions** under **Build and deployment → Source**. Then open **Actions → Deploy to GitHub Pages** and run the workflow. Later pushes to `main` deploy automatically.

## Configure Google sign-in (optional)

The page includes Firebase Authentication integration, but the Firebase values are placeholders until configured:

1. Create or select a project in the [Firebase console](https://console.firebase.google.com/) and register a web app.
2. In **Authentication → Sign-in method**, enable **Google**.
3. In **Authentication → Settings → Authorized domains**, add `zayrfour-creator.github.io`.
4. Copy the Firebase web app's `apiKey`, `authDomain`, `projectId`, and `appId` into the `firebaseConfig` object in `index.html`.
5. Commit the update to `main`; GitHub Pages will redeploy automatically.

Firebase web configuration is intended to be used in a browser; access is controlled by Firebase settings and security rules, not by hiding the API key. Do not put service-account credentials or other private secrets in this repository.

Google sign-in only authenticates users. Feed posts, friends, and game sessions remain local demo data and are not synced online.
