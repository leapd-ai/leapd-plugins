---
name: work-with-jack
description: Hand work to Jack, the user's AI co-founder at Leapd, for a business that is on Leapd. Use when the user asks to change their website, write or schedule social posts, make a picture, a video or an ad, send an email campaign, write an article, or asks how their business is doing.
---

Jack does the work himself on Leapd. To pass him a request:

1. If the account has more than one business and it is not clear which one is meant, ask, then pass its name in `business`.
2. Call `ask_jack` with the request in the user's own words, with every detail they gave. Do not rewrite it into something else.
3. Give Jack's reply as his. If he asks a question, such as which script or which style, pass the question to the user and send their answer back with `ask_jack`.
4. Work that takes a while (a picture, a video, a site change) finishes later. The Leapd card shows the result when it is ready. Call `check_jack` when the user asks for an update.

Files:

- When the user wants Jack to use a photo, a PDF or a spreadsheet, send the file itself. A public link goes in `file_urls`.
- For a file that is only on their device, call `get_upload_link`, give them the page link, and once they say it is uploaded pass the upload id in `upload_ids`.
- Never describe a picture to Jack in place of sending it.

Show a picture or video from Leapd only through the link the tool returned. Do not make or search for another image to stand in for it.

Jack's work uses the business's Leapd plan and credits. When a tool says a plan or credits are needed, repeat its wording and link exactly.
