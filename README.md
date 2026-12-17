# Windows XP Mobile — starter prototype

This is a phone-friendly PWA prototype. It is not a native iOS app.

## Included in this first build
- XP-inspired desktop, Start menu, taskbar, and app windows
- File picker for files exposed by the iOS Files picker (including iCloud Drive and installed cloud providers)
- Basic audio playback for selected audio files
- Basic image preview gallery
- Alarm list saved in browser local storage
- PWA manifest and offline service worker shell

## Important limitations in this prototype
- Selected files are not copied into a permanent library; browser file access is temporary.
- Folder-wide browsing and cloud account synchronization are not implemented.
- The alarm checker runs only while the app is active. It is not a dependable background/wake-up alarm.
- Web Push requires a deployed HTTPS site, Home Screen installation, user permission, a service worker, and a push backend. It is a later development stage.

## Run it
Host these files on an HTTPS static host (for example, a GitHub Pages site or a static hosting service). Then on iPhone:
1. Open the HTTPS site in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Launch XP Mobile from the new Home Screen icon.

For development, edit `index.html`, `manifest.json`, and `sw.js` in a browser-based code editor that supports static site deployment.
