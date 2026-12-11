# Architecture and quality

A short technical companion to the [README](../README.md) and the [case study](case-study.md). The source code is private; this page describes how the product is put together and how its numbers were checked.

## Content pipeline

Course content is prepared before release and compiled into the site. Nothing about a course is produced when a student visits.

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
  I -- yes --> J[Production build includes the course]
```

What the automated validation covers:

- **Schema:** every record has the same fields, and a grade breakdown must make sense (for example, parts that do not add up are shown as unclear instead of drawn as a chart).
- **Placement:** each course is placed in the right degree and year according to the official yearbook plan.
- **No copying:** a summary may not repeat a long run of words from its source.
- **Release check:** the build fails if a private file or an original PDF ended up in the published output.

## Runtime

```mermaid
flowchart LR
  U[Student on phone or laptop] --> S[Static site on Netlify]
  S --> SW[Service worker: reopen a saved summary offline]
  S --> F1[Netlify Functions]
  F1 --> BL[(Netlify Blobs)]
  BL --> R[Private owner report]
```

- The site is a static bundle with client-side routing. Every path answers with the app, so direct links and refreshes work.
- A small set of Netlify Functions receives anonymous usage events and ratings, and serves one read-only number. Data lives in Netlify Blobs. There is no user table, because there are no accounts.
- A service worker lets a saved summary reopen without a connection.
- Security headers are set at the host: no MIME sniffing, no framing, a strict referrer policy and a locked-down permissions policy.
- Optional features, such as the page transitions and the rating, sit behind flags that remove them from the interface and stop their requests.

## Quality

| Check | Result |
| :--- | :--- |
| Unit tests (Vitest) | 784 passed, 5 skipped, 29 files |
| End-to-end tests (Playwright) | 1,186 cases in 20 spec files: 593 on a desktop profile and 593 on a phone profile |
| Accessibility scan (axe-core, WCAG 2.0 to 2.2 A and AA rules) | 0 violations in 24 scans of the live site: home, a degree page, a summary, a course page, the accessibility statement and the privacy page, each on desktop and phone, in light and dark mode |
| Layout stability | CLS 0.658 → 0.020 on the summary page, simulated slow mobile load |

Beyond automation, the suite checks things a scan cannot: that keyboard focus is visible and ordered, that touch targets are large enough, that text stays readable at 200% zoom on a 320px screen, that nothing scrolls sideways, and that the page still works in forced-colors mode.

## How the numbers were checked

Checked on December 11, 2026:

- **21 degrees and the per-degree counts:** read from the live home page.
- **797 courses:** counted in the data bundle that the live site serves. A course can appear in several degrees, so the per-degree counts add up to more than 797.
- **784 unit tests:** a fresh run of the unit suite on the release version.
- **1,186 end-to-end cases:** the test runner's own listing of the end-to-end suite.
- **0 accessibility violations:** a fresh axe-core scan of the live site, 24 page and mode combinations.
- **CLS 0.658 → 0.020, 238 courses and 13 degrees in version 1, 2,000+ users in launch week:** figures recorded by me at the time. They describe version 1 and can no longer be re-measured on today's site.

Automated accessibility scans find only part of the possible problems, so the numbers above are evidence of care and not a claim of full compliance.

© 2026 Roei Omer. All rights reserved.
