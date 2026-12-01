# Case study: Syllabus Bekitzara

How I took a recurring student problem and turned it into a live product. For the product overview and screenshots, see the [README](../README.md). The product is live at [syllabus-bekitzara.netlify.app](https://syllabus-bekitzara.netlify.app).

**Role:** Creator & Product Lead · Co-developed with Adi Mizrachi · **Launched:** October 25, 2026 · **Platform:** Web, Hebrew, mobile-first

## The problem

Each course at Ben-Gurion University has a detailed official syllabus. The documents are thorough, but at the start of a semester a student needs only a handful of facts from each one, for every course they are considering:

- Is attendance required?
- How is the final grade built?
- How much homework and project work is there, and in what team size?
- What accommodations exist for students called up for reserve duty?

Finding those answers means opening several long documents and comparing them by hand. In practice, students ask the same questions in group chats every semester, and some discover the rules only after the semester has started.

## Who it is for

Students choosing or planning their courses. The product is in Hebrew and designed mainly for phones. Students who serve in the reserves are an important group, because accommodation rules differ from course to course.

## The goal

Give students a fast, reliable way to see the key facts for all their courses in one place, as a companion to the official syllabi rather than a replacement. The official syllabus stays the authority, and the product says so.

## Key decisions and trade-offs

### 1. Prepared, reviewed content instead of live AI answers

Every course summary is prepared and reviewed before it is published. Nothing is generated when a student opens a page.

*Trade-off:* adding a course takes more work up front. In return, every answer is consistent, can be checked against its source, and loads instantly. For information students use to plan their semester, reliability mattered more than speed of coverage.

### 2. A review step before publishing

Course information moves through a fixed sequence: extraction from the official documents, structuring, a plain-language summary, automated checks and a final review. Only courses that pass review appear on the live site.

*Trade-off:* coverage grows at the pace of review. Accuracy came before coverage.

### 3. Being open about gaps

Some syllabi leave out a fact or contradict themselves, for example about how the final grade is split. Instead of choosing one version, the card states that the syllabus is unclear and points the student to the official document. In those cases no grade chart is drawn.

### 4. No accounts

There is no sign-up. A student's course selection is kept on their own device, and a summary can be shared through a link that contains only course numbers.

*Trade-off:* no cross-device sync or personal history. In return, there is no barrier to first use and much less personal data to handle.

### 5. Measuring use while respecting privacy

To learn whether the product helps, the site uses privacy-friendly analytics and a small, fixed list of usage events, plus an optional star rating. Usage events and ratings contain no names, emails or free text, and detailed records are deleted after a short retention period.

*Trade-off:* less detail than standard product analytics, but enough to see which features are used, and a much smaller privacy footprint.

## Challenges

- **Inconsistent source documents.** Syllabi differ in format and level of detail, and some are scanned documents. The content process had to turn all of them into the same set of facts, and handle missing or contradictory information explicitly.
- **Phones first.** Links shared on social media open inside the Instagram or Facebook in-app browser, so sharing and saving a summary had to work there too, not only in a regular browser.
- **Layout stability.** On slower phones, the summary page jumped while course details loaded. Fixing it required reserving space for content before it arrived and loading the main text font earlier. Preloading every font file was tested and dropped, because it delayed the first paint on slow connections.

## Improvements after the first version

- Expanded from 8 to 13 study programs within a week of the first version.
- Added star ratings and privacy-friendly usage measurement to learn what students actually use.
- Cut layout shift on the summary page from 0.658 to 0.020 CLS, measured in a simulated slow mobile load.
- Ran an accessibility audit covering focus, contrast, touch targets and screen-reader text, and published an accessibility statement.
- Corrected course details when errors were found, and added privacy, terms and accessibility pages.

## How it was built

Development was AI-assisted. I used Claude Code to implement the product, while I owned the specification, the product and design decisions, content review, testing and what went live. The site is built with React, TypeScript and Vite, hosted on Netlify, and tested with Vitest, Playwright and axe-core, including tests that run against the production build.

## Results

| | |
| :--- | :--- |
| **2,000+ users** | in launch week (from October 25, 2026) |
| Courses reviewed and published | **238** |
| Study programs covered | **13** |
| Layout shift (CLS) on the summary page | **0.658 → 0.020** |

Course and program counts reflect the live site in December 2026.

© 2026 Roei Omer. All rights reserved.
