---
name: edit-site-code
description: Edit the code of a Leapd-hosted site on this computer and send the changes to its preview. Use in Claude Code when the user asks to download their Leapd site's code, change it locally, or push changes back to Leapd.
---

This works where commands can be run on the user's computer, such as Claude Code. The site must be hosted on Leapd, on a paid plan.

1. Call `download_code` with the `business` when the account has more than one. Run the download command it returns. It unpacks the site into a folder.
2. Read `LEAPD.md` in that folder before changing anything. It says what can be changed and what stays with Leapd, such as sign-in and data wiring.
3. Make the changes the user asked for inside the folder.
4. Call `push_code` with a short `summary` of what changed. Run the command it returns from inside the project folder. A large change is sent in parts by itself.
5. If the push is refused, tell the user the reason the tool gave and fix that, then send again.
6. Call `check_preview` until it says ready or failed. Give the user the preview address, or what the build reported.

The changes go to the site's preview. The live site changes only when the user publishes from Leapd, so say that the change is in preview and not live.

The links in these commands work for 15 minutes and for this business only. Do not print them back to the user beyond the command itself.
