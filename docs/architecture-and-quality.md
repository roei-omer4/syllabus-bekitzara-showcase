# Architecture and quality

A companion to the [README](../README.md) and the [case study](case-study.md). The source code is private; this page describes how the product is put together.

## Content pipeline

Course content is prepared before release and built into the site. Nothing about a course is produced when a student visits.

```mermaid
flowchart TD
  A[Official course syllabi] --> B[Text extraction]
  B --> C{Scanned document?}
  C -- yes --> D[OCR]
  C -- no --> E[Normalization]
  D --> E
  E --> F[Structured course record: attendance, grading, assignments, reserve duty, notes]
  F --> G[Plain-language summary written and reviewed]
  G --> H[Automated validation]
  H --> I{Passed review?}
  I -- no --> G
  I -- yes --> J[Published on the site]
```

The automated checks make sure every record has the same fields, that each course sits in the right degree and year, and that summaries are written in their own words.

## How the site runs

```mermaid
flowchart LR
  U[Student on phone or laptop] --> S[Static site on Netlify]
  S --> SW[Saved summaries reopen offline]
  S --> F1[Small server functions]
  F1 --> BL[(Storage for anonymous usage data)]
```

- The site is a static web app, so pages load quickly and direct links work.
- A few small server functions handle anonymous usage events and ratings. There are no accounts and no user profiles.
- Saved summaries can be reopened without a connection.

## Quality

| Area | Approach |
| :--- | :--- |
| Unit tests | More than 1,000 automated tests in total, covering search, selection, sharing, grading display and course placement |
| End-to-end tests | Real user flows on desktop and phone |
| Accessibility | Automated scans of the live site on desktop and phone, in light and dark mode, found no issues |
| Layout stability | The summary page stays still while it loads, including on slower phones |

Beyond scans, the tests check that keyboard focus is visible and in order, that touch targets are large enough, and that text stays readable when enlarged.
