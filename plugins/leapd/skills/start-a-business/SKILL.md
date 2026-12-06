---
name: start-a-business
description: Turn an idea into a business with Leapd. Use when the user has a business idea and wants to build it, name it, check the market for it, or get a website for it.
---

To start a business from an idea:

1. Call `get_started` if you have not yet in this conversation. It says who is connected, which businesses they already have, and whether they left a setup unfinished. If they did, offer to pick it up.
2. Call `start_business` with the `idea`, gathered from what the user already said. Leapd answers with a sharper version of the idea and name options. It may ask one clarifying question first: put the user's answer in `clarification` and call again.
3. Show the name options as a numbered list and let the user choose one or give their own.
4. Call `start_business` again with the sharpened `idea` and the chosen `name`. Leapd answers with the market for it and the next step.
5. Pass on the next step as the tool gives it. When it says a plan is needed, repeat the wording, the price and the link exactly. Mention what is free in the meantime: a logo, a website audit, a competitor search.

Offer `design_logo` once the business has a name.

Say only what a tool reported as done. A sharpened idea or a market estimate is not a finished business.
