<div align="center">

<img src="img/logo.png" width="160" alt="Image Bender icon">

<h1>Image Bender</h1>

A Mac app for corrupting images by hand without breaking the file.<br>
Byte-level glitch tools with the dangerous parts locked, so the result always opens. No AI, just bytes.

[Download](https://github.com/socialistmonkey/UX_Project/releases/latest) · [Prototype](https://www.figma.com/proto/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender?page-id=2%3A6&node-id=35-2&starting-point-node-id=35%3A2&scaling=min-zoom&content-scaling=fixed) · [Figma file](https://www.figma.com/design/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender) · [App code](app/)

<br>

<img src="img/demo.gif" width="900" alt="Image Bender in use: opening an image, corrupting it with the tools and exporting it">

</div>

## Project details

- Student: Luka Biniashvili
- Platform: macOS desktop (Electron app)
- Figma design file: https://www.figma.com/design/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender
- FigJam research board: https://www.figma.com/board/IqRHbLA7YBbxhtnzLH2CIS/ux-research-image-bender
- Prototype: [clickable flow in Figma](https://www.figma.com/proto/pcAjQoWQ1kEq07wu0OsP3W/ux-project-image-bender?page-id=2%3A6&node-id=35-2&starting-point-node-id=35%3A2&scaling=min-zoom&content-scaling=fixed) (page 06, flow: corrupt one image and export it so it still opens)
- Download (Mac, Apple silicon and Intel): [latest release](https://github.com/socialistmonkey/UX_Project/releases/latest)
- App code: [app/](app/) (the Image Bender project version, run with `npm install` then `npm start`)

## The idea in one sentence
Image Bender lets glitch artists corrupt an image byte by byte and lock safe zones so the file still opens, for when preset filters feel fake and databending by hand keeps destroying the file.

## Concept
Image Bender is a Mac app for glitch art. You open an image, break it with real byte-level effects and save a file that still opens.

It is for everyone who wants to play with images, and especially for artists and experimentalists. Instead of jumping between many websites and apps to get one look, you get many kinds of glitches in one place, see every change live on the picture, and can undo or compare with the original at any time. Unlike JPG Glitch, which has four sliders and shrinks the image, it has many corruption methods and keeps the original size.

There are three ways to work:
- One-click recipes for a quick result
- Tools with plain-language settings for more control
- A hex editor for editing the bytes directly

The parts of the file that hold it together (headers, sizes, tables) are locked as safe zones, so the damage only lands where it is safe. There are no filters and no AI.

**What the research changed:** I started out thinking the main problem was files breaking. The interviews showed something else: people jump between many tools and work by slow trial and error. So the main idea became many glitches in one place with a live preview, and the safe zones became the safety net underneath. More in [concept.md](04-structure/concept.md) and [insights.md](03-define/insights.md).

## What is in this repository
- [01-idea](01-idea/): the idea and 10 references
- [02-research](02-research/): benchmark of 3 competitors, interview guide, interviews (P1, P3 and P2, a synthetic participant)
- [03-define](03-define/): affinity map, insights, persona, journey map, problem and How Might We questions
- [04-structure](04-structure/): concept, sitemap, user flow and wireframes
- [05-ui](05-ui/): UI kit, screens, logo and UI review
- [06-prototype](06-prototype/): test plan and handoff spec for the Figma prototype
- [app](app/): the Image Bender app code

## Status
- [x] Step 1 · Idea and references (due: session 2)
- [x] Step 2 · Benchmark and interviews (due: session 3)
- [x] Step 3 · Insights, persona, journey map, problem (due: session 4)
- [x] Step 4 · Concept, sitemap, user flow, wireframes (due: session 5)
- [x] Step 5 · UI kit, screens, heuristic review (due: session 6)
- [x] Step 6 · Prototype, test, case study (due: final review)

**Ready for the final review.**

## AI use (whole project)

- Claude Code
- Research
- Figma MCP: I connected Claude to my Figma file through the Figma MCP,
- Organization 
- Guides (mostly How To questions)
