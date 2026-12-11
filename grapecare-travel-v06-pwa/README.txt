GRAPECARE TRAVEL COMPANION — v0.6 / Bilingual PWA Edition

1. Upload all files (except this README) to a static HTTPS host, preserving names and paths. GitHub Pages works. Open the published URL in Chrome or Safari. The PWA is not yet hosted.
2. Offline ready is displayed after service worker control and cache verification. Test airplane mode and restart on Android and iPhone. Install using Chrome menu or Safari Share > Add to Home Screen. In-app Messenger browsers may not support installation.
3. portable.html is the same bilingual handbook without installation; distribute separately if needed. Data is scoped to the file/origin; data from earlier local HTML does not automatically migrate to a new hosted PWA.
4. Release updates: regenerate index.html AND portable.html from same source, bump cache version consistently in sw.js and index.html, deploy all assets together. Existing user storage keys remain unchanged. The new worker waits until user accepts the update or all old clients close.
5. English source content, links and contact details carried over from v0.5.1; Filipino translation requires native-speaker review, especially immigration/legal terms. Logo is provisional reconstruction. Confirm contacts and current guidance before employee distribution.
6. No analytics, backend or account. Checklist and travel dates are stored locally where permitted. Browser storage may be cleared or evicted. External links need internet.
