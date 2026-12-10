# Step 3 · Insights

The affinity map is on the FigJam research board (section "Affinity map"): 36 notes from P1, P2 (synthetic) and P3, sorted into 7 clusters.

![Affinity map with 7 clusters](img/affinity-map.png)

How I count: N = 2 real interviews (P1, P3). P2 is a synthetic participant (see `02-research/interviews/P2.md`), so it is listed next to the count but never counted as a person.

## Top 3 insights

1. **We saw that people jump between many different tools for one picture and nobody has one go-to tool (2 of 2: P1, P3; also P2 synthetic) because each tool only does one look or one kind of glitch, so the design must put many kinds of corruption in one place, so people do not have to collect tools.**
   Evidence: P1 "Sometimes I use 5/7 websites or apps to edit a pic I took." and switches to a new tool when one feels limited. P3 "I would like to have all those type of tools in one place." and could not show a session because they have no go-to tool. P2 (synthetic) combines Audacity, a hex editor and Preview.

2. **We saw that people work by trial and error and judge the result only by looking at it (2 of 2: P1, P3; also P2 synthetic) because they make glitch images for fun, without a plan, so the design must show every change live on the picture and make it safe and quick to try again (undo, compare with the original).**
   Evidence: P1 picks tools because "you try something and see the result immediately" and keeps adjusting until it "looks nice". P3 does it because they were "just having fun". P2 (synthetic) wishes they could "see what's happening live" instead of exporting and checking.

3. **We saw that the process feels limited and too slow, so people do it rarely or give up (2 of 2: P1, P3) because the easy tools are limited and the powerful methods take a lot of time and setup, so the design must be quick to start with (one-click results) while still allowing deeper, precise control.**
   Evidence: P1 found the tools "limited" sometimes. P3: "...how bothersome it can be while I enjoy the product and the process but it takes a lot of time and dedication." and has not experimented much for a long time.

## Hypothesis that turned out wrong
Before the interviews I thought the main problem was that files break and get lost, because that was my own experience when databending by hand, and I built Image Bender around locked safe zones. The interviews showed that this is only part of it: only 1 of 2 real people had files break (P3), and they fixed it with Ctrl+Z, while P1 never had a file break at all. What both real people struggled with was something else: tools scattered across many websites and apps, trial and error, and how much time it takes. Safe zones still matter for people who edit bytes by hand (P3, P2 synthetic), but the bigger need is one place with quick, live results.

## What the hypothesis got right
- Files really do break when you edit bytes by hand. P3 edits hex codes by hand and said files broke "many times".
- JPEGs break easily. What surprised P3 most was how easy it is to corrupt a JPEG file. This is why the safe zones lock the parts that hold the file together (headers, sizes, tables).
- People want a safety net. P3's safety net was Ctrl+Z, so a broken file costs them a step back, not the whole picture. That is why Image Bender keeps both the safe zones and undo.

So safe zones stay in the app, but as a safety net under the main feature (many kinds of glitches in one place), not as the main feature.
