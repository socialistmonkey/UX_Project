# Step 6 · Test plan

Prototype link (view only): [clickable flow in Figma](https://www.figma.com/proto/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender?page-id=2%3A6&node-id=35-2&starting-point-node-id=35%3A2&scaling=min-zoom&content-scaling=fixed)

Flow tested: corrupt one image and export it so it still opens (Figma page 06, starts at "01 Start - empty state").

About 12 minutes per tester, 3 tasks phrased as goals, 3 testers (T1, T2, T3). I stay silent when they struggle. No names in this repository, only T1–T3.

## Testers
- T1: one of my real interviewees (P1 or P3)
- T2: someone new who has not seen the app
- T3: someone new who has not seen the app

If a tester cancels: 2 tests plus a longer think-aloud is still fine. Zero is not.

## Setup
- Image Bender is a Mac app, so the test runs on a laptop with the prototype in the browser, full screen, "fit to screen". The frames are 1440 × 900.
- Start on screen 01. Close every other tab.
- Have this file and `test-results.md` open on my phone or on paper to take notes. No recording.

## Script

### 1. Intro and consent (1 min)
"Thanks for helping. I'm testing my design, not you. You can't do anything wrong. This is a clickable prototype, so not every button works. If something does nothing, just try something else.
Please think aloud: say what you look at, what you expect and what surprises you.
I'll take notes but won't record anything, and I won't write your name anywhere. You can stop at any time. Is that OK?"

Go on only after a clear yes.

### 2. Warm-up (1 min)
"Have you ever made a picture look glitchy or broken on purpose? With what?"

### 3. Tasks (about 8 min)
I read each task out loud and don't use button names.

1. **Break the picture.** "You have a photo open in this app. Make it look glitchy and broken, and keep the result."
   Success: they open the picture, pick a recipe or a tool, and press Apply. They reach screen 04 "Applied".
2. **Save it.** "You like how it looks now. Save it so you can open it later."
   Success: Export → Save file (or one of the "Save picture as" items). They reach screen 06 "Saved".
3. **Go back.** "You changed your mind about the effect. Get the photo back to how it was before."
   Success: they press Undo and reach screen 02b, the picture without the effect.

If they are stuck for 30 seconds, I ask: "What did you expect to happen?" I give no hints. If they still can't do it after that, I mark the task "failed" and go to the next one.

### 4. Close-out questions (2 min)
1. "What was the hardest part?"
2. "Was anything confusing or surprising?"
3. "What did you think the coloured bar under the picture means?" (the file map)
4. "Would you use something like this? Why or why not?"
5. "Anything else you want to say?"

Then: "Thank you, that really helps."

## What I log for each task
- Result: done / done with help / failed
- Hesitations (pauses longer than about 5 s) and wrong clicks, with the screen
- What they said (their real words only)
- Severity for each problem: 0 not a problem · 1 cosmetic · 2 slows them down · 3 blocks the task

Everything goes into `test-results.md`, one row per observation. Score = severity × number of testers who hit it. I fix the top 3 and save before and after screenshots in `img/`.

## Blind walk (separate from the 3 tests)
A classmate gets only the prototype link and the goal "Corrupt one image and save it so it still opens". No help from me. I note where they stop or click something that doesn't work, and any gap in the flow.
