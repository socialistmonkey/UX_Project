# Step 6 · Handoff spec

Written spec of the prototype flow "Corrupt one image and export it so it still opens" (Figma page 06). The same notes are next to the screens in Figma: [Handoff notes frame](https://www.figma.com/design/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender?node-id=52-182). Layers and components are named, so Dev Mode shows them by name.

Screens are 1440 × 900. Every link is an instant jump with no animation. The flow starts on 01.

## Screens
| # | Frame | What it shows |
|---|---|---|
| 01 | Start - empty state | No file open. Drop card with Open an image… |
| 02 | Picture opened - nothing picked yet | sample.bmp is open, no tool chosen |
| 02b | Picture opened - after Undo | Same as 02, reached with Undo |
| 03 | Pixel sort - preview | Pixel sort settings on the right, preview on the picture |
| 04 | Applied - Pixel sort kept | The effect is kept, the file map shows your edits |
| 05 | Export menu open | Save file, Save picture as PNG / JPEG / WebP |
| 06 | Saved - success | Status bar says Saved sample.bmp |
| 07 | Error - tool not for this file | Not for this file group open, toast with error icon |

## What each click does
- **01:** Open… and Open an image… go to 02.
- **02:** the Pixel sort tool goes to 03. Any recipe button, including Surprise me, applies at once and goes to 04. The Not for this file header goes to 07. Undo and Redo do nothing, there is nothing to undo yet.
- **02b:** same as 02, reached by pressing Undo on 04, 05 or 06. Redo goes back to 04.
- **03:** Apply goes to 04. Cancel goes back one step. Undo goes to 02.
- **04:** Export ▾ goes to 05. Undo goes to 02b.
- **05:** Save file and every Save picture as item go to 06. Undo goes to 02b.
- **06:** end of the main flow. Undo goes to 02b.
- **07:** Dismiss on the toast, or the open Not for this file header, goes back to the screen you came from. The Pixel sort tool still goes to 03.

## When each state appears
| State | Screen | Trigger | What the user sees |
|---|---|---|---|
| Empty | 01 | No file is open | Drop card, status bar "Ready" |
| Nothing picked | 02, 02b | A file is open, no tool chosen | Right panel "Nothing picked yet" |
| Preview | 03 | A tool is chosen | Status bar "Previewing. Press Apply to keep it." |
| Applied (success) | 04 | After Apply or any recipe | Status bar "Applied Pixel sort. ⌘Z undoes it." |
| Menu open | 05 | After Export ▾ | Menu at the top right under the button |
| Saved (success) | 06 | After any Save item | Status bar "Saved sample.bmp" |
| Error | 07 | A tool that cannot work on the open file type is picked | Toast with a black square "!" icon and a sentence; stays until dismissed |

The error is shown by icon + sentence, never by colour alone. In the prototype the example error is PNG row filters on a BMP.

Prototype shortcut: every recipe leads to the same Pixel sort result. In the real app each recipe does a different corruption.

## When content runs long
- Recipe labels wrap to two lines (for example Hard drive failure, Cassette chew). The button grows from 31 to 48 px high and the grid keeps two columns.
- Not designed yet (open questions): a long file name in the tab, a toast message longer than one line, a tool list taller than the left panel. In the real app the left panel scrolls and the tool groups fold.

## Components, type, colour and spacing (from the UI kit, Figma page 04)
- **Components:** Button (Default, Primary, Disabled), Segment button (On, Off), Tab (On, Off), Tool button (Default, On, Locked), Input (Default, Focused), Toolbar. On the screens there are also Recipe button, Recipe button wide and Menu item layers.
- **Type:** Helvetica Neue for the interface, the same font the app uses: panel heading 15 bold, body 13 / 18, labels and help 12 (muted), hints and section labels 11. Menlo for the status bar and hex view (11).
- **Colour:** the Image Bender colour variables. The screens are black and white only: bg #000000, panel #0a0a0a, text #f2f2f2, muted #a8a8a8, faint #858585, accent #ffffff. The file map uses safe #8a8a8a, tables #4a4a4a, locked #1c1c1c. The toast on 07 is light grey (#f2f2f2) with near-black text.
- **Spacing:** 4 · 8 · 12 · 16 · 24 · 32 · 48 px. 4 icon to label, 8 between buttons and list rows, 12 inside controls, 16 panel padding, 24 between panel sections, 48 page margins.

## Known limits of this prototype
- Toolbar buttons look active on every screen even where they do nothing (Undo and Redo on 02, Redo on 03 to 06).
- Only one tool (Pixel sort) and one error (PNG row filters) are linked. Other tools and recipes are not wired.
- No phone version. This is a macOS app and the test is done on a Mac.
