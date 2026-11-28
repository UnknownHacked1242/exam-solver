EXAM SOLVER PWA - FIRST PROTOTYPE

This is a starter prototype for testing OpenRouter's free vision model.

CURRENTLY IMPLEMENTED
- PWA manifest and service worker
- Save/forget OpenRouter API key in this browser
- Select multiple image files
- Send images to nvidia/nemotron-3.5-super-vl:free
- Display and copy the returned answer

NOT YET IMPLEMENTED
- Textbook PDF ingestion and searchable knowledge library
- Persistent folder watching (Android browser restrictions mean we will use folder/file selection or a native helper)
- PDF answer-sheet export
- Secure server-side key storage
- Model fallback

IMPORTANT SECURITY
This prototype stores the API key in browser localStorage and calls OpenRouter directly.
Use only for your own private testing. Do not publish a deployed copy containing your key,
and do not share the key. A public multi-user version needs a backend proxy with secrets
stored server-side.

HOW TO HOST
A PWA needs HTTPS (or localhost). Upload these files to a static HTTPS host such as
GitHub Pages. Then open the HTTPS URL in Chrome on Android and choose
Chrome menu > Add to Home screen / Install app.

FIRST TEST
1. Open the app over HTTPS.
2. Paste your OpenRouter key and save it.
3. Select one clear question-paper photo.
4. Tap Read and solve paper.
5. Check the response and report any error message.

Model: nvidia/nemotron-3.5-super-vl:free
Endpoint: https://openrouter.ai/api/v1/chat/completions
