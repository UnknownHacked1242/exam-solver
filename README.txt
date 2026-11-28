EXAM SOLVER PWA - AUTO-LOAD SAVED FOLDER ON SOLVE

One-time setup:
1. Tap "Connect Question_paper folder (one-time setup)".
2. Select HiCamHi/Question_paper and grant read access.

Normal use:
- Add new question paper images to that folder.
- Press "Read and solve paper".
- The app retrieves the saved directory handle and reloads all current images automatically before sending them to the AI.
- No separate load-folder button.

Android/browser limitation:
The browser may require renewed permission after the PWA is closed or its permission is revoked. If permission is denied, reconnect the folder once. The app cannot bypass Android storage permissions.

Replace index.html and sw.js in the GitHub repository root. Cache version is exam-solver-v4.
Model: nvidia/nemotron-3.5-super-vl:free
