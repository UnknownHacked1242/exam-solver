EXAM SOLVER PWA - UPDATED FOLDER PICKER PROTOTYPE

Select the Question_paper folder using the folder picker. The app loads supported
image files (JPG/JPEG/PNG/WebP/GIF/BMP) and sorts them by relative path/name.
You can also select individual images as a fallback.

IMPORTANT ANDROID LIMITATION
This web app uses the browser's directory-upload picker (webkitdirectory). It does
not continuously monitor the phone folder in the background. You may need to select
the folder again after reopening the app. A true persistent folder watcher requires
a native Android app or a browser-supported persistent File System Access API.

The app sends selected images to OpenRouter model:
nvidia/nemotron-3.5-super-vl:free

The API key is stored in browser localStorage. This is a personal prototype only.
Do not publish your key or share it. Do not upload confidential documents to free
hosted inference endpoints. AI output must be checked.

Host all files at an HTTPS URL (e.g. GitHub Pages), replacing the old index.html,
manifest.webmanifest, sw.js and icon.svg with the files in this package.
