<p align="center">
  <img src="assets/hero-banner.png" alt="Syllabus Bekitzara: everything that matters in a syllabus, in brief. The home page on a laptop and a course summary on a phone." width="100%">
</p>

<h1 align="center">Syllabus Bekitzara · סילבוס בקצרה</h1>

<p align="center">
  Pick your courses, and see what actually matters in each syllabus, on one page.
</p>

<p align="center">
  <strong><a href="https://syllabus-bekitzara.netlify.app">Try the live product</a></strong>
  &nbsp;·&nbsp;
  <a href="docs/case-study.md">Case study</a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/roei-omer/">LinkedIn</a>
</p>

## Before the semester starts

Every semester starts with a pile of PDFs. Each course has a long syllabus, and somewhere inside it are the few things a student really needs to know: is attendance mandatory, how much is the final exam worth, how big is the project team, and what happens if you get called up for reserve duty. Finding those answers means opening document after document and comparing them by hand. Many students skip that, ask in the class group chat, and find out the rules after the semester has already begun.

Syllabus Bekitzara, Hebrew for "syllabus in brief", was built for exactly that moment. A student chooses a degree or searches for a course, ticks the courses they are considering, and gets one clear summary. It can be shared on WhatsApp, saved to the phone or printed. No sign-up, no waiting.

## See it in action

<p align="center">
  <img src="assets/gifs/demo-desktop.gif" alt="Screen recording: search for a course, open a degree, add three courses and read one summary with attendance, grading and reserve-duty details." width="880">
</p>
<p align="center"><sub>Search or browse, tick your courses, and get one summary. The interface is in Hebrew. <a href="assets/video/demo-desktop.mp4">Watch the full-quality video</a>.</sub></p>

<table align="center">
  <tr>
    <td align="center" valign="top"><img src="assets/gifs/demo-mobile.gif" alt="Screen recording on a phone: open a faculty, pick a degree, add courses and open the summary." width="270"></td>
    <td align="center" valign="top">
      <img src="assets/gifs/opening-desktop.gif" alt="The short opening animation on desktop: the logo draws itself, then the page appears." width="460"><br>
      <img src="assets/gifs/opening-mobile.gif" alt="The short opening animation on a phone." width="170">
    </td>
  </tr>
  <tr>
    <td align="center"><sub>The same flow on a phone. <a href="assets/video/demo-mobile.mp4">Video</a></sub></td>
    <td align="center"><sub>A short branded opening of about 4 seconds, shown here without its middle moment</sub></td>
  </tr>
</table>

## The impact

| | |
| ---: | :--- |
| **800+** | courses summarized and reviewed |
| **20+** | degrees across five faculties |
| **1** | page for a whole semester, instead of a pile of syllabi |
| **0** | sign-ups needed |
| **1,000+** | automated tests behind every release |

## What it does for students

- **The facts that matter, up front.** Attendance, how the grade is built, assignments, team size and reserve-duty accommodations, for every course.
- **One summary for the whole semester.** Courses from different years and degrees sit side by side, so planning takes minutes instead of an evening.
- **Search that understands students.** Find a course by name or number, and see every degree where it is offered.
- **Honest when a syllabus is not.** If a syllabus leaves something out or contradicts itself, the summary says so instead of guessing.
- **Made for the phone.** Hebrew, right to left, and easy to share in a class group.
- **Accessible by design.** Built to work with a keyboard, a screen reader and larger text, with an accessibility statement on the site.

## A closer look

### Find your degree

<p align="center">
  <img src="assets/screenshots/degree-accordion-desktop.png" alt="The home page lists degrees grouped by faculty, each degree with its course count." width="880">
</p>
<p align="center"><sub>Degrees are grouped by faculty, so a growing catalogue stays easy to scan. On a phone the groups start closed and the page stays short.</sub></p>

<p align="center">
  <img src="assets/screenshots/degree-accordion-mobile.png" alt="The home page on a phone, with the faculty groups closed and one group open." width="640">
</p>

### Pick your courses

<p align="center">
  <img src="assets/screenshots/degree-page-desktop.png" alt="A degree page with year tabs. Each course row shows attendance, exam weight and reserve-duty status, and three courses are selected." width="880">
</p>
<p align="center"><sub>Each course shows its key facts before you even open it. Selected courses gather in one bar that leads to the summary.</sub></p>

<p align="center">
  <img src="assets/screenshots/search-desktop.png" alt="Search results for a course name, grouped by degree." width="880">
</p>
<p align="center"><sub>One search covers every degree.</sub></p>

### Your summary

<p align="center">
  <img src="assets/screenshots/summary-desktop.png" alt="A summary of three courses side by side, with attendance, exam weight, assignments, reserve-duty status and a grade chart." width="880">
</p>
<p align="center"><sub>The whole semester on one page: share it, save it for offline use, print it, or rate it.</sub></p>

<p align="center">
  <img src="assets/screenshots/course-page-desktop.png" alt="A single course page with its key facts and a grade breakdown chart." width="880">
</p>

<p align="center">
  <img src="assets/screenshots/summary-desktop-dark.png" alt="The same summary in dark mode." width="880">
</p>
<p align="center"><sub>Dark mode follows the device setting.</sub></p>

### Built for the phone

<p align="center">
  <img src="assets/screenshots/mobile-flow.png" alt="Four phone screens: search, a degree page with selected courses, a course page and the summary." width="900">
</p>

## Built with care

Every summary is prepared and reviewed before it goes live, so students get the same reliable answer every time. The product grew from a first launch to more than 20 degrees, and the quality bar stayed the same: automated tests on desktop and phone, accessibility checks, and real decisions about what students need first.

A few choices shaped it:

- **Trust over speed.** Summaries are reviewed in advance rather than generated on the spot, because students plan their semester with them.
- **No accounts.** A student's selection stays on their own device, so there is nothing to sign up for.
- **Privacy in mind.** Usage is measured anonymously, with no names and no personal details.
- **Design chosen by comparison.** Layout ideas were mocked up and compared on a phone and a laptop before one was picked.

## How it was built

I led the product from the first idea to launch and beyond: the problem, the scope, the content rules, the design decisions and what went live. The code was written with AI coding agents, which I directed with clear product briefs and reviewed through screenshots, recordings and tests. The result is a modern web app in React and TypeScript, hosted on Netlify.

For the product story and the thinking behind it, read the [case study](docs/case-study.md). For a look under the hood, see [architecture and quality](docs/architecture-and-quality.md).

The source code is private. This repository is the public showcase of the product.

<p align="center">
  <a href="https://syllabus-bekitzara.netlify.app">Live product</a> ·
  <a href="https://www.linkedin.com/in/roei-omer/">LinkedIn</a>
</p>
