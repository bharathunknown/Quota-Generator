RAILWAY QUOTA GENERATOR - WINDOWS DESKTOP APP

This project wraps the existing offline HTML quota generator in an Electron
desktop window and builds a portable Windows x64 EXE.

BUILD THE EXE ONLINE (NO ANDROID STUDIO OR LOCAL BUILD TOOLS REQUIRED)

1. Sign in to GitHub in your browser.
2. Create a new repository (for example: railway-quota-generator).
3. Upload all files and folders from this project, including the hidden
   .github folder. Keep index.html, main.js and package.json at repository root.
4. Open the repository's Actions tab.
5. Select "Build Windows EXE" and click "Run workflow".
   Alternatively, push a commit to the main branch.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run and download the artifact named
   "Railway-Quota-Generator-Windows-EXE".
8. Extract the downloaded ZIP. Run the .exe inside.

The EXE is a portable Windows x64 app; it does not require installation.
It runs locally and is designed to work without internet after download.
Saved data uses the app's local browser storage on that Windows user profile.
Printing uses the Windows print dialog.

NOTES
- This is an unsigned personal-use build. Windows SmartScreen may show a
  warning for an app downloaded from the internet; only run it if you trust
  the source and have verified the project.
- The workflow builds on GitHub-hosted Windows machines. You need a GitHub
  account and internet access for the build/download process.
- The HTML generator's quota rules and data-entry behavior are included as-is.
  Test sample trains and allocations before relying on operational output.
