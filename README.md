# Windows XP Mobile — Build 0.2

This release is limited to the three reported bugs:
1. iPhone standalone layout: viewport-fit, safe-area padding, dynamic viewport height, and fixed icon sizing/grid.
2. Video playback: select a video from the Files picker or My Computer; playback uses an HTML5 video element with iOS inline playback controls.
3. Full-size pictures: image thumbnails open a dedicated viewer using object-fit: contain so the complete image is visible at the largest size that fits.

## Update GitHub Pages
Replace the existing repository-root `index.html`, `manifest.json`, and `sw.js` with these files. Keep them at the repository root, commit, then reopen the Home Screen app. The service worker cache version has changed to v0.2.

## iOS media notes
Safari supports only video formats/codecs it can decode. MP4 with H.264 video and AAC audio is the safest choice. Some MOV, MKV, WebM, and unusual codecs may not play.
Selected files are accessed through temporary browser object URLs; this is not permanent library storage.
The image viewer fits the full image to the available screen area and does not crop it. Image zoom depends on Safari/iOS gesture behavior.

The alarm remains foreground-only; this build does not add background alarm delivery or push notifications.


## Build 0.2.1
Standalone layout fix: #app is now position:fixed with all four edges at 0 instead of height:100vh/100dvh (which resolved short in iOS Home Screen mode). Taskbar now extends through the bottom safe area. Service worker cache bumped to v03.

## Build 0.2.2
Home Screen (display-mode: standalone) only: desktop icons roughly 2x larger, taskbar reduced to a fixed 64px and pinned to the bottom edge. Cache bumped to v04.

## Build 0.2.3
Home Screen icons reduced ~10%, taskbar lowered/shortened to 56px, music art banner hidden while a video plays (returns for audio). Cache v05.
