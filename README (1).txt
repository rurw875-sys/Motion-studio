MOTION Studio PWA

Files:
- index.html: app interface
- manifest.webmanifest: installable app metadata
- sw.js: offline app-shell cache
- icon.svg: app icon

IMPORTANT:
A PWA must be served from HTTPS (or localhost) for install and offline caching.
Opening index.html directly as a file will let you preview it, but Install/offline features will not activate.

Android install:
1. Upload the contents of this folder to an HTTPS static host (for example GitHub Pages).
2. Open the resulting HTTPS page in Chrome on Android.
3. Use the Install button if it appears, or Chrome menu (three dots) > Install app / Add to Home screen.
4. Open MOTION once while online so the app shell is cached. It can then open offline.

Project saving:
The project list and edit settings are stored in this browser on this device. This prototype does not embed the original video files in project saves; re-import source media to continue editing after closing the browser.

Limitations:
This is a PWA prototype, not a native APK. Audio track mixing, full multi-clip editing, and full export/render pipeline are not implemented yet. Browser storage can be cleared by Android/Chrome settings.
