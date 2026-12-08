# Playbook

A private, offline-ready web app hosted on GitHub Pages.

## How it stays private on a public site

GitHub Pages on a free account is always public, so this site keeps the *content* private instead:

1. **Encrypted before upload.** All playbook content is encrypted with **AES-256-GCM** before it is committed. `index.html` only holds the scrambled data (`ct`), a random salt and IV.
2. **Key from a passphrase.** When you unlock, your device turns the passphrase into the key with **PBKDF2-SHA256, 600,000 rounds**. The passphrase is never stored in this repo or on GitHub.
3. **Decrypted only in your browser.** The Web Crypto API decrypts it locally. Without the passphrase, the data can't be read.
4. **Offline.** `sw.js` (a service worker) caches the app, so after the first load it opens with no signal. Add it to your Home Screen for an app icon.

The weak point is the passphrase: keep it private and long.
