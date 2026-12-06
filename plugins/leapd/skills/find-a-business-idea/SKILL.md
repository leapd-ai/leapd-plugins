---
name: find-a-business-idea
description: Come up with business ideas that fit a person, using Leapd. Use when the user wants a business idea, a side income, something to start on their own, or asks what kind of business would suit them.
---

To find a business idea with Leapd:

1. Gather what the user already said about themselves: their job, skills, interests, how much time they have, and who they would like to sell to. Ask one short question only if you know nothing about them.
2. Call `generate_business_ideas` with that in `about`. Put topics they like in `interests` and anything they ruled out in `avoid`. It is free, three runs a day.
3. Show the three ideas as numbered options. For each one give the idea in a line, who it sells to, and the real businesses Leapd found that already earn money doing something similar. Keep those figures exactly as the tool gave them.
4. Ask which one they want to go on with, or whether they want three different ones.
5. When they pick one, move to building it with `start_business` (see the `start-a-business` skill). They do not need to repeat the idea.

Say only what the tool reported. An idea with a market estimate is not a business that has been built yet.
