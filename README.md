<p align="center">
  <img src="assets/hero-banner.png" alt="Syllabus Bekitzara: everything that matters in a syllabus, in brief. The renewed home page on a laptop and the summary on a phone." width="100%">
</p>

<h1 align="center">Syllabus Bekitzara · סילבוס בקצרה</h1>

<p align="center">
  A Hebrew web product that turns long university syllabi into one clear, shareable summary.<br>
  <em>Bekitzara</em> means "in brief". Built end to end with AI agents, under my product direction.
</p>

<p align="center">
  <strong><a href="https://syllabus-bekitzara.netlify.app">Open the live product</a></strong>
  &nbsp;·&nbsp;
  <a href="docs/case-study.md">Case study</a>
  &nbsp;·&nbsp;
  <a href="docs/architecture-and-quality.md">Architecture and quality</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/roei-omer/">LinkedIn</a>
</p>

## At a glance

| | |
| ---: | :--- |
| **21** | degrees, grouped by faculty (version 1 had 13) |
| **797** | reviewed and published courses (version 1 had 238) |
| **0** | axe accessibility violations in 24 scans of the live site: 6 pages, desktop and phone, light and dark |
| **784 + 1,186** | automated tests: 784 unit tests passing, plus 1,186 end-to-end cases across desktop and phone |
| **0.658 → 0.020** | layout shift (CLS) on the summary page, in a simulated slow mobile load |
| **2,000+** | users in launch week (from October 25, 2026) |

<sub>Counts were checked against the live site and the source on December 11, 2026. A course can belong to several degrees, so the per-degree counts on the home page add up to more than 797. Details and how each number was measured: <a href="docs/architecture-and-quality.md#how-the-numbers-were-checked">architecture and quality</a>.</sub>

## See it in action

<p align="center">
  <img src="assets/gifs/demo-desktop.gif" alt="Screen recording: search for a course, open a degree, add three courses and read one summary with attendance, grading and reserve-duty details." width="880">
</p>
<p align="center"><sub>Search or browse, tick the courses you care about, and get one summary. The interface is in Hebrew (right to left). <a href="assets/video/demo-desktop.mp4">Full-quality video</a>.</sub></p>

<table align="center">
  <tr>
    <td align="center" valign="top"><img src="assets/gifs/demo-mobile.gif" alt="Screen recording on a phone: open a faculty, pick a degree, add courses and open the summary." width="270"></td>
    <td align="center" valign="top">
      <img src="assets/gifs/opening-desktop.gif" alt="The opening animation on desktop: the logo draws itself, then the page appears." width="460"><br>
      <img src="assets/gifs/opening-mobile.gif" alt="The opening animation on a phone." width="170">
    </td>
  </tr>
  <tr>
    <td align="center"><sub>On a phone. <a href="assets/video/demo-mobile.mp4">Video</a></sub></td>
    <td align="center"><sub>The 4.35-second opening, shortened here (the signature stamp in the middle is cut from this preview)</sub></td>
  </tr>
</table>

## The problem

Every course at Ben-Gurion University has a detailed official syllabus. When students plan a semester they usually need only a few facts from each one: is attendance required, how is the grade built, how much project work is there, and what accommodations exist for students called up for reserve duty. Collecting those facts across several courses takes time, and the same questions come up again and again in student groups.

## The solution

Syllabus Bekitzara puts those facts side by side. A student picks a degree or searches for a course, ticks the courses they are considering, and gets one summary in plain language. They can share it as a link, save it to the phone or print it, with no sign-up.

Every summary is prepared and reviewed before it is published. Nothing is generated when a student opens a page, so answers are consistent, checkable and fast. When a syllabus leaves something out or contradicts itself, the card says so instead of guessing.

It is an independent student project and is not affiliated with Ben-Gurion University. The official syllabus is always the authoritative source, and every card points to it.

## What I shipped in the renewed version (December 2026)

| | Version 1 (October 2026) | Version 2 (now) |
| :--- | :--- | :--- |
| Degrees | 13 | **21**, grouped by faculty |
| Courses | 238 | **797** |
| Home page | a flat list of degrees | a **faculty accordion**: closed on phones, three columns from 760px |
| Degree page | course lists | **years, then an electives section**, with a compact search and an "add" control on every row |
| Course | summary cards only | a **page for every course**, with animated page transitions |
| Search | by name or number | grouped results with **per-degree counts**, and a link that reopens the same search |
| Comparison | none | a **compare view** for courses |
| Opening | none | a **signature opening**, tuned from 6.6 to 4.35 seconds |

## A tour of the product

### Home: choose a degree by faculty

<p align="center">
  <img src="assets/screenshots/degree-accordion-desktop.png" alt="The degree list as a faculty accordion in three columns: engineering, exact sciences, humanities and social sciences, management and health, each degree with its course count." width="880">
</p>
<p align="center"><sub>Twenty-one degrees in five faculties, each with its course count. On a phone the faculties start closed, so the page stays short.</sub></p>

<p align="center">
  <img src="assets/screenshots/degree-accordion-mobile.png" alt="The home page on a phone: the faculties closed, and the engineering faculty open." width="640">
</p>

### Search and degree pages

<p align="center">
  <img src="assets/screenshots/search-desktop.png" alt="Search results for a course name, grouped by degree, with a count per degree and an add button on every result." width="880">
</p>
<p align="center"><sub>Search finds a course across all degrees and shows where it appears. The same course can be selected from any degree.</sub></p>

<p align="center">
  <img src="assets/screenshots/degree-page-desktop.png" alt="A degree page with year tabs and an electives tab. Each course row shows attendance, exam weight and reserve-duty status. Three courses are selected and a bar offers to open the summary." width="880">
</p>
<p align="center"><sub>Each row shows the three facts students ask about most. Selected courses collect in a bar that leads to the summary.</sub></p>

### The summary

<p align="center">
  <img src="assets/screenshots/summary-desktop.png" alt="A summary of three courses side by side, each with attendance, final exam weight, assignments, reserve-duty status and a grade pie chart." width="880">
</p>
<p align="center"><sub>One page for the whole semester: share, save for offline use, print or rate it. Each card links to the official syllabus.</sub></p>

<p align="center">
  <img src="assets/screenshots/course-page-desktop.png" alt="A single course page with its key facts, a grade breakdown chart and a note about the grading rule." width="880">
</p>

<p align="center">
  <img src="assets/screenshots/summary-desktop-dark.png" alt="The same summary in dark mode." width="880">
</p>
<p align="center"><sub>Dark mode follows the system setting.</sub></p>

### On a phone

<p align="center">
  <img src="assets/screenshots/mobile-flow.png" alt="Four phone screens: search, a degree page with three selected courses, a course page and the summary." width="900">
</p>

## Product decisions

- **Prepared, reviewed content instead of live AI answers.** For information students use to plan a semester, reliability mattered more than speed of coverage. Adding a course takes more work up front, and every answer can be checked against its source.
- **Say what is unclear.** When a syllabus contradicts itself, for example about how the final grade is split, the card says so and draws no chart. When a credit value is missing, it is taken from the degree's official yearbook and labelled as such.
- **Coverage follows the yearbook.** Each degree lists the courses its official yearbook presents, including electives and service courses from other departments, placed in the year they are taken. Placements are checked automatically against the yearbook plan.
- **No accounts.** A course selection stays on the student's device, and a shared link contains only course numbers. The trade-off is no cross-device sync; the gain is no barrier to first use and very little personal data.
- **Privacy-friendly measurement.** Aggregate visit statistics and a small, fixed set of anonymous usage events, plus an optional 1 to 5 star rating. No names, emails or free text.
- **Choose by comparing options.** The faculty accordion was one of four layout options (A to D), each shown in mockups with real data and checked on phone and desktop before I chose. The opening animation went through a series of timing variants, each recorded as a video, from 6.6 seconds down to 4.35.
- **Accessibility is a requirement, not a pass at the end.** The site aims at Israel's accessibility standard (SI 5568, level AA) and WCAG 2.2 AA. Keyboard use, focus, contrast, touch targets, zoom and screen-reader text are covered by automated tests, "reduce motion" skips the opening, and the published accessibility statement is honest about what has and has not been audited.

## How it was built

I am the product owner: I defined the problem, the scope and the content rules, and I made every product and design decision. The implementation was done by AI agents: Claude Code writes the code on branches, a planning agent turns my decisions into precise task briefs, and a design agent proposes layout options for me to choose from. Nothing reaches the live site without my explicit approval, and I release only after the automated tests pass.

```mermaid
flowchart LR
  A[Official syllabi] --> B[Extraction, OCR for scans]
  B --> C[Structured course records]
  C --> D[Validation and review]
  D --> E[Static build]
  E --> F[Live site]
  F --> G[Anonymous usage events]
  G -.->|what students actually use| H[Next decisions]
```

More on the pipeline, the stack and the test strategy: [architecture and quality](docs/architecture-and-quality.md).

## Stack

| | |
| :--- | :--- |
| **Front end** | React 19, TypeScript, Vite, React Router, hand-written CSS with design tokens, Heebo and Gveret Levin fonts |
| **Data** | One structured record per course, built into the bundle at release; a build step that checks the data before anything is published |
| **Back end** | A few small Netlify Functions and Netlify Blobs for anonymous usage events, ratings and the owner's private report |
| **Hosting** | Netlify, with security headers |
| **Quality** | Vitest for unit tests, Playwright for end-to-end tests on desktop and phone, axe-core for accessibility |

## Source code

The source code is private. This repository is the public showcase of the product: the documentation, the numbers and the screenshots.

## Contact

**Roei Omer**, third-year Industrial Engineering and Management student at Ben-Gurion University of the Negev (AI specialization, Hetz honors program), focused on product.

[LinkedIn](https://www.linkedin.com/in/roei-omer/) · [Live product](https://syllabus-bekitzara.netlify.app) · [Case study](docs/case-study.md)

© 2026 Roei Omer. All rights reserved.
