# Step 5 · UI review

UI kit and screens are in Figma (page 04 UI kit, page 05 Screens). Exports: `img/ui-kit.png` and `img/screens/`.

## Desktop notes (why some phone rules look different here)
Image Bender is a Mac desktop app, not a phone app, so I follow the macOS rules (Apple HIG for macOS) where the course gives phone numbers. I emailed the professor about this.
- **Frame size 1440 × 900.** This is a common MacBook screen size. The app window opens at about 1480 × 920, so 1440 × 900 shows the real layout without scaling.
- **Body text 13 px, not 16 px.** 13 px is the standard macOS body size and the size the real app uses. 16 px is for phones, which people hold further away and read on smaller screens.
- **Buttons about 25–30 px tall, not 44 pt.** 44 pt is for fingers. On a Mac you click with a mouse or trackpad pointer, and macOS controls are normally 22–30 px tall. Buttons still have 8 px between them, so they are easy to hit.

## Accessibility checks
- **Text contrast at least 4.5:1: passes.** Calculated from the colour variables (WCAG formula):

  | Text colour | On bg #000000 | On panel #0a0a0a | On panel-2 #151515 |
  |---|---|---|---|
  | text #f2f2f2 | 18.8:1 | 17.7:1 | 16.3:1 |
  | muted #a8a8a8 | 8.8:1 | 8.3:1 | 7.7:1 |
  | faint #858585 | 5.7:1 | 5.4:1 | 4.9:1 |

  Primary button: black on white 21:1 (14.7:1 on hover). Error toast: near-black on #f2f2f2, about 18:1. Two exceptions, both allowed by WCAG: disabled buttons (2.3:1; disabled controls have no contrast rule) and the ✕ on image tabs (3.2:1; non-text icons need 3:1). Control borders #6e6e6e are 3.6–4.1:1, also above the 3:1 for non-text.
- **Targets: desktop size, see Desktop notes.** Buttons 25–30 px tall with 8 px gaps, tool rows 30 px tall and 200 px wide.
- **No meaning by colour alone: passes.** The error toast has a black square "!" icon and a sentence. Locked tools say "Not for this file" and why. The file map has a legend with words (Safe to edit, Tables, Locked, Your edits).
- **No dark patterns: passes.** No sign-up, no payments, no hidden options. Leaving is as easy as starting: close the tab or the app. Saving never overwrites the original file.

## Heuristic review: my own pass (heuristics 1, 2, 3, 5, 9)
Severity: 0 not a problem · 1 cosmetic · 2 slows people down · 3 blocks the task (fix before the test).

| Heuristic | Finding | Severity | Fix |
|---|---|---|---|
| 1 Visibility of system status | Every step says what happened in the status bar (Previewing, Applied, Saved). But screen 06 says "Saved sample.bmp", which sounds like the original was overwritten. The real app saves a new file, sample-bent.bmp. | 2 | Change the message to "Saved as sample-bent.bmp" on screen 06 (and page 05). |
| 1 Visibility of system status | Undo and Redo look active on screens where there is nothing to undo or redo (02, and Redo on 03–06). | 1 | Use the Disabled button variant there. |
| 2 Match with the real world | Recipes and tools use plain words (Bit crusher, Pixel sort, Not for this file). "Hex" and the file map are technical words, but they have a legend and a tour. | 1 | Keep. Check in the tests whether people understand the file map (close-out question 3). |
| 3 User control and freedom | Undo, Redo, History, Cancel, Esc and Hold to compare. Every change can be taken back. | 0 | None. |
| 5 Error prevention | Tools that would break the file are moved to "Not for this file", and the safe zones lock headers and sizes, so a broken file can't happen by accident. | 0 | None. |
| 9 Help users recover from errors | The error toast says what and why ("Only works on PNG files (this one is BMP)") but not what to do next. | 1 | Add the way out: "Convert it to PNG first (Convert ▾ → Copy as PNG)." |

No severity-3 problems in my own pass.

## Heuristic review: classmate (heuristics 1, 2, 3, 5, 9)
Reviewer: one classmate, on the main journey in the prototype.

**Work in progress, to be continued.** The classmate review has not been done yet.

| Heuristic | Finding | Severity | Fix |
|---|---|---|---|
| 1 Visibility of system status | | | |
| 2 Match with the real world | | | |
| 3 User control and freedom | | | |
| 5 Error prevention | | | |
| 9 Help users recover from errors | | | |

All severity-3 problems are fixed before the usability tests.
