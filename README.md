<p align="center">
  <img src="assets/hero-banner.png" alt="Syllabus Bekitzara: everything that matters in a syllabus, in brief. Home page of the live site." width="100%">
</p>

<h1 align="center">Syllabus Bekitzara</h1>

<p align="center">
  A web product that turns long university syllabi into one clear, shareable summary for students.<br>
  <em>Bekitzara</em> is Hebrew for "in brief".
</p>

<p align="center">
  <strong><a href="https://syllabus-bekitzara.netlify.app">Open the live product</a></strong>
  &nbsp;·&nbsp;
  <a href="docs/case-study.md">Read the case study</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/roei-omer/">LinkedIn</a>
</p>

## Impact at a glance

| | |
| ---: | :--- |
| **2,000+ users** | in launch week (from October 25, 2026) |
| **238** | courses reviewed and published |
| **13** | study programs covered |
| **~97%** | less layout shift on the summary page |

<sub>Course and program counts reflect the live site in December 2026. Layout shift (CLS) fell from 0.658 to 0.020 on the summary page in a simulated slow mobile load.</sub>

## Product demo

<p align="center">
  <img src="assets/demo-flow.gif" alt="Screen recording: the student opens the site, picks a study program, selects three courses and opens a summary with attendance, grading and reserve-duty details." width="880">
</p>

<p align="center"><sub>Pick a program, select courses, get one summary. The interface is in Hebrew.</sub></p>

## Problem and solution

Every course at Ben-Gurion University has a detailed official syllabus. When students plan a semester, they usually need only a few facts from each one: is attendance required, how is the grade built, how much work is there, and what accommodations exist for students called up for reserve duty. Collecting those facts across several courses takes time, and the same questions come up again and again in student groups.

Syllabus Bekitzara puts those facts side by side. A student chooses a program, selects courses and gets one summary in plain language, with a link to the official course catalogue. No sign-up is needed.

It is an independent student project, not an official university product. The official syllabus remains the authoritative source.

## My role

**Creator & Product Lead.** I identified the problem, defined the product and led it from first idea to launch and the improvements after it: product specification, user flow and interface design, the content process, quality checks, testing and release. Co-developed with Adi Mizrachi.

Development was AI-assisted. I used Claude Code to implement the product, while I owned the specification, the product and design decisions, content review, testing and what went live.

## Key features

| | |
| :--- | :--- |
| **The facts that matter, in one place** | Attendance, grade breakdown with a chart, assignments, pass conditions and reserve-duty accommodations for each course |
| **Fast course selection** | Browse 13 programs by year, or search by course name or number |
| **One summary for several courses** | Mix courses from different years and programs |
| **Share, save and print** | A link that always shows the latest version, an offline copy and a print layout |
| **Clear about gaps** | When a syllabus leaves something out or contradicts itself, the card says so instead of guessing |
| **Built for phones and Hebrew** | Right-to-left design that also works inside the Instagram and Facebook in-app browsers |
| **Feedback without an account** | A 1 to 5 star rating and a quick way to report an error |

## Product and engineering decisions

- **Prepared content instead of live AI answers.** Every summary is prepared and reviewed before it is published, and nothing is generated when a student opens a course. Answers stay consistent, checkable and fast.
- **A review step before anything goes live.** Course information goes through a fixed process, and only reviewed courses reach the live site:

```mermaid
flowchart LR
  A[Official syllabi] --> B[Extraction and structuring]
  B --> C[Plain-language summaries]
  C --> D[Automated checks]
  D --> E[Review]
  E --> F[Published on the site]
```

- **Privacy by default.** No accounts, no ads, and course selections stay on the device. Usage is measured with privacy-friendly analytics and a small, fixed set of events, without personal identifiers.
- **Accessibility as a requirement.** Keyboard use, focus, contrast, touch targets and screen-reader text were audited, and the site publishes an accessibility statement.

Built with React, TypeScript and Vite, hosted on Netlify, and tested with Vitest, Playwright and axe-core.

## Quality and results

- **Tested before release.** Automated unit, end-to-end and accessibility tests, including a suite that runs against the production build.
- **Stable on phones.** The summary page used to jump while course details loaded. Layout shift dropped from 0.658 to 0.020 CLS, measured on that page in a simulated slow mobile load.
- **Grew quickly.** Coverage grew from 8 to 13 study programs within a week of the first version.

## Screenshots

<p align="center">
  <img src="assets/screenshots/courses-desktop.png" alt="Program page for Industrial Engineering and Management with year tabs and three selected courses." width="880">
</p>
<p align="center"><sub>Program page: courses grouped by year, with selected courses collected in a bar that leads to the summary.</sub></p>

<p align="center">
  <img src="assets/screenshots/summary-pie-desktop.png" alt="Summary cards for two courses: one shows attendance, final exam weight and a grade pie chart; the other notes that its syllabus is inconsistent about grading." width="880">
</p>
<p align="center"><sub>Summary cards: key facts at a glance and a grade chart. On the right, the syllabus is inconsistent about grading, so the card says so instead of drawing a chart.</sub></p>

<p align="center">
  <img src="assets/screenshots/home-mobile.png" alt="Home page on a phone: course search and the list of study programs." width="260">
  &nbsp;
  <img src="assets/screenshots/courses-mobile.png" alt="Course selection on a phone with three courses selected." width="260">
  &nbsp;
  <img src="assets/screenshots/summary-mobile.png" alt="The summary on a phone, with share, save and rating controls." width="260">
</p>
<p align="center"><sub>On a phone: search or choose a program, select courses, then share or save the summary.</sub></p>

## Source code

The source code is private.

## Contact

**Roei Omer**, Industrial Engineering and Management student at Ben-Gurion University of the Negev (AI specialization, Hetz honors program)

[LinkedIn](https://www.linkedin.com/in/roei-omer/) · [Live product](https://syllabus-bekitzara.netlify.app) · [Case study](docs/case-study.md)

© 2026 Roei Omer. All rights reserved.
