# Firefox: disable AI features

[user.js](user.js) is a copy (2026-12-01) of https://github.com/vmorkhat/vm-portable-settings/blob/master/firefox/user.js

It turns off Firefox AI features: AI controls, ML engine, sidebar chatbot, link previews, smart tab groups, PDF alt text, visual search, semantic history. It also turns off page translation.

## Apply
1. Open `about:support`, then "Profile Folder", "Open Folder".
2. Close Firefox.
3. Copy `user.js` into that folder. If a `user.js` exists, back it up and append these lines.
4. Start Firefox and check a value in `about:config`, e.g. `browser.ml.enable` = `false`.

## Undo
1. Close Firefox and remove the lines from `user.js`.
2. Start Firefox and reset the changed values in `about:config`. They stay in `prefs.js` otherwise.

## Rules for agents
- Ask the user before changing a Firefox profile.
- Review upstream changes before updating this copy.
