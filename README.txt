MYMESSENGER

Upload all files in this folder to the ROOT of the existing GitHub Pages repository, replacing the previous app files:
- index.html
- manifest.webmanifest
- sw.js
- icon.svg
- icon-192.png
- icon-512.png
- icon-maskable-512.png

PWA notes:
- HTTPS is required; GitHub Pages provides it.
- Chrome on Android should offer Install app when manifest, icons and service worker are available.
- If Chrome only offers Create shortcut, use that; the app remains usable.
- The Service Worker cache is now mymessenger-v3. Close and reopen the installed app after deployment if old assets remain visible.

Local storage:
- Existing platform, merchant, language and saved custom message preferences remain under deliveryMessengerSettingsV2.
- Day/Night preference uses myMessengerThemeV1.
- Sent Today history uses myMessengerSentTodayV1 and stores the phone number and message locally on that device for quick reopening.
- Clearing Saved preferences removes the original preferences and custom templates. It does not clear Sent Today or theme preference.
- Clearing browser site data removes all local app data.

Messaging:
- WhatsApp and SMS open with a prefilled message. The user reviews and sends manually.
- No integration with courier platform APIs and no automated sending.

Floating window:
- Document Picture-in-Picture is available only in browsers that support the API and permit it in the current context.
- If unsupported, use Android Recent Apps > app icon > Pop-up view, where the device supports that feature.
