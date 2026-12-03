# Timesheet site – notes for Claude

- The owner speaks Hebrew. Answer in Hebrew, short and plain. After each change, give the link with a refresh add-on: https://ths4154423-sudo.github.io/timesheet/?v=<CACHE_VERSION number>
- This repo (ths4154423-sudo/timesheet): the whole site is `index.html` (GitHub Pages). Pushing to `main` deploys it.
  - Raise `CACHE_VERSION` in `sw.js` on every change.
- Bridge server: ths4154423-sudo/my-gesher (`server.js`, runs on Render, deploys automatically from main).
  - Never break the dresses route "/".
  - Never change the `apps-script` folder.
  - Rate limits, AI assistant (`API['ai-assist']`, Anthropic key `ANTHROPIC_API_KEY` set on Render), images and `/api/status` diagnostics all live here.
- Data: Firebase Firestore. Rules are in `firestore.rules`.
  - hours/<empId>, settings/<empId> (personal prefs: chatTheme, chatWall, chatWalls, chatThemes, …), chats/<chatId>, meta/appSettings (ai settings).
- Main admin email: t0504154423@gmail.com.
- The owner wants changes live directly: commit and push to main.
- Test with Playwright: serve the folder (`python3 -m http.server 8103`), mock Firebase and the bridge, block the service worker.
