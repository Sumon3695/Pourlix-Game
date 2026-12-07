# Pourlix Android starter project

This is the first Android project package for Pourlix. It contains a simple Android WebView shell and a 200-level water-sort puzzle demo.

## Build an APK with GitHub Actions
1. Upload the contents of this folder to the `Pourlix-Game` GitHub repository (not the outer ZIP file if you want Actions to run immediately).
2. Ensure the default branch is named `main`.
3. Open the repository's **Actions** tab and enable workflows if GitHub asks.
4. Select **Build Pourlix APK** and press **Run workflow**, or push a commit to `main`.
5. When the workflow finishes, open its run, scroll to **Artifacts**, and download `Pourlix-debug-apk`.

## Important current limitations
- This is a starter/demo build, not a finished production game.
- The Android app checks for an internet connection before opening the game, but the puzzle content itself is bundled in the app.
- Google Sign-In, Firebase/cloud progress, leaderboard, secure server-side reward validation, payment processing, and AdMob are NOT connected yet.
- No cash reward is paid by this project. A real reward system needs a secure backend, fraud prevention, clear eligibility/terms, and an appropriately managed payment setup.
- Puzzle generation and level balancing need further testing before publishing.

## Next development stage
Configure Firebase Authentication with Google sign-in and a cloud database, then add a trusted backend for progress validation and reward eligibility. Never commit service-account private keys, passwords, or other secrets to a public repository.
