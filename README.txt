ZAMKAZY CREATOR DESK — VERSION 1.0 PROTOTYPE

WHAT THIS IS
A mobile-first offline-capable web app prototype. It is not yet a native APK and it does not call an AI service. Story outlines and social packs are template-based. Saved projects, characters and voice profiles are stored in the browser on this device.

FILES
- index.html: app interface and functionality
- manifest.json: installable web app metadata
- sw.js: offline cache service worker

PHONE-ONLY TESTING
1. Install Acode from its official Google Play listing or its official website.
2. Extract this ZIP into a folder named zamkazy_creator_desk_v1.
3. Open index.html in Acode's preview/browser.
4. Test the Story Studio, Character Vault, Prompt Studio and Voice Bible.
5. Check that saved data remains after closing and reopening the page.

INSTALLABLE VERSION
For the install prompt and service-worker offline caching, the files must be served from HTTPS or localhost. A local file preview may not enable PWA installation. The next stage is publishing the folder on a free HTTPS host such as GitHub Pages, then opening the published site in Chrome and using its menu > Add to Home screen / Install app.

DATA
The prototype stores data in browser localStorage. Clearing browser site data may erase it. Export/backup is not yet implemented. Do not store sensitive personal information in this prototype.

NEXT DEVELOPMENT TASKS
- Add edit/delete and export for all saved records.
- Add project-to-character and project-to-clip linking.
- Add secure cloud sync only after a privacy design.
- Add real AI through a server-side API; never embed secret API keys in the app.
