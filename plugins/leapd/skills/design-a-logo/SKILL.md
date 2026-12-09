---
name: design-a-logo
description: Design a logo for a business with Leapd. Use when the user asks for a logo, a brand mark, or logo ideas for a business name.
---

To design a logo:

1. You need the business name and one line about what it does. Ask only for what is missing.
2. Offer the palettes as numbered options: indigo, harbor, emerald, terracotta, green, lilac, amber dark, blue dark. If the user has no preference, pick the one that suits the business and say which you chose.
3. Call `design_logo` with `brand_name`, `description` and `palette`. It is free, one set a day.
4. Name each option in a line so the user can choose by number. The options themselves show in the Leapd card.
5. When they choose, call `pick_logo` with the `set_id` and the `option_id`. It saves the logo to their account. Pass on what the tool answers.

Show a logo only as the tool returned it. Do not draw another one in its place.

If today's free set is used, say so with the wording the tool gives, and offer the other free tools: a website audit or a competitor search.
