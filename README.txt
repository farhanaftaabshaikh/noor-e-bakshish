NOOR-E-BAKSHISH — STARTER PROTOTYPE

Files:
- index.html: green-and-gold reading app interface
- manifest.json: installable web-app metadata
- sw.js: basic app-shell offline cache

Demo admin password: NoorAdmin2026

IMPORTANT LIMITATIONS:
1. This is a browser prototype, not a signed Android APK/AAB and not yet a Google Play Store app.
2. PDF upload is stored only in the current browser/device using IndexedDB. It does NOT publish the PDF to every user's phone.
3. The demo password is visible in the source code and is NOT secure. Do not use it for a real public release.
4. To meet the requested public admin upload/replace feature, connect a backend such as Firebase/Supabase with real admin authentication and cloud PDF storage. Then add an Android build wrapper and test it before Play Store submission.
5. First test by serving these files from HTTPS or localhost. Open index.html directly may prevent service-worker installation.
