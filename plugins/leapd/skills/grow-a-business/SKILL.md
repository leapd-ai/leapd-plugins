---
name: grow-a-business
description: Check and grow a business that already has a website, using Leapd. Use when the user asks to audit a website, find competitors, get more customers, show up in AI search, or bring an existing business to Leapd.
---

For a business the user already runs:

- **Audit a website.** Call `audit_website` with the `url`. Leapd reads the homepage the way search engines and AI assistants read it. Give the three most important fixes first, in plain words, then offer the rest. Free, three a day, any public site.
- **Find competitors.** Call `find_competitors` with the `url`. It can take up to a minute. List each competitor with one line on how it differs. Free, three a day.
- **Set the business up on Leapd.** Call `grow_business` with the `url` alone. Leapd reads the site and finds its competitors. Ask what they want most, as numbered options: showing up in AI search, more customers, or LinkedIn. Call `grow_business` again with the `goal` (`ai_search`, `customers` or `linkedin`) and pass on the next step as the tool gives it.

When a tool says a step needs a plan, repeat what it says, with the price and the link exactly as given.

Do not paste a long report in full. Name each finding in a line and give the key numbers.
