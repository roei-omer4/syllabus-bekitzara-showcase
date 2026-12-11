# Case study: Syllabus Bekitzara

How I took a recurring student problem and turned it into a live product, and then rebuilt it into something much bigger. For the overview, screenshots and demos, see the [README](../README.md). The product is live at [syllabus-bekitzara.netlify.app](https://syllabus-bekitzara.netlify.app).

**Role:** Creator and Product Lead · **Launched:** October 25, 2026 · **Renewed:** December 2026 · **Platform:** web, Hebrew, mobile-first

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

Give students a fast, reliable way to see the key facts for all their courses in one place, as a companion to the official syllabi rather than a replacement. The official syllabus stays the authority, and the product says so. This is an independent student project and is not affiliated with Ben-Gurion University.

## Version 1: launch (October 2026)

Version 1 covered 8 study programs on day one and 13 within a week, with 238 reviewed courses. It had search, course selection, one combined summary, sharing, an offline copy, print, ratings and privacy-friendly measurement. It was used by more than 2,000 people in its first week.

## Version 2: from a pilot to a real catalogue (December 2026)

The next goal was to make it the place to look up any course a student can take in their degree, and not only a selection of them. As coverage grew, the home page also had to change. Version 2 had three goals: cover the degrees students actually study, make the site feel like a finished product, and keep the same level of reliability and accessibility while growing.

### 1. Coverage: 13 to 21 degrees, 238 to 797 courses

I changed the coverage rule. Instead of "the courses that were easy to summarize", each degree now lists every course its official yearbook presents for credit, including electives and service courses taught by other departments, each placed in the year it is normally taken. Placements are checked automatically against the yearbook plan, so a mistake shows up as a failing check and not as a confused student.

The coverage grew in rounds, one department at a time, in an order that started with my own degree and the closest ones. Each round followed the same steps: collect the official syllabi, extract and structure them, review, validate, and only then publish.

### 2. Navigation: a faculty accordion

With 21 degrees, the flat list on the home page was about one and a half phone screens long. I asked a design agent for options and received four layouts (A to D) with mockups built from the real degree names and counts. I compared them on a phone and on a desktop, and chose option D: degrees grouped by faculty in an accordion. On phones the faculties start closed. From 760px wide they are open in three columns.

One small decision with large effect: the page never shows a "total courses" per faculty, because a course can belong to several degrees and the sum would be misleading.

### 3. A page for every course, and a product with character

Courses got their own pages, with animated transitions that carry the course name from the list to the page heading, an unfolding card and a page turn. These run only where the browser supports them and never with "reduce motion", and they can be switched off by a flag.

The site also got a short signature opening: the logo draws itself and a stamp lands. I treated the length of the opening as a product decision and not a taste question. It started at 6.6 seconds. I asked for shorter variants, watched each one as a recorded video on desktop and on an iPhone, and gave feedback on the names phase and the hold after the stamp. It settled at 4.35 seconds in total. It can be skipped by tap or keyboard, and the tests cover that.

## Key decisions and trade-offs

### 1. Prepared, reviewed content instead of live AI answers

Every course summary is prepared and reviewed before it is published. Nothing is generated when a student opens a page.

*Trade-off:* adding a course takes more work up front. In return, every answer is consistent, can be checked against its source, and loads instantly. For information students use to plan their semester, reliability mattered more than speed of coverage.

### 2. A review step before publishing

Course information moves through a fixed sequence: extraction from the official documents (with OCR for scanned ones), structuring, a plain-language summary, automated checks and a final review. Only courses that pass review appear on the live site. One of the automated checks rejects a summary that copies a long run of words from the source.

*Trade-off:* coverage grows at the pace of review. Accuracy came before coverage.

### 3. Being open about gaps

Some syllabi leave out a fact or contradict themselves, for example about how the final grade is split. Instead of choosing one version, the card states that the syllabus is unclear and points the student to the official document. In those cases no grade chart is drawn. Where a syllabus is from an earlier year, the course is marked with that year. Where a credit value is taken from the yearbook, the label says so.

### 4. No accounts

There is no sign-up. A student's course selection is kept on their own device, and a summary can be shared through a link that contains only course numbers.

*Trade-off:* no cross-device sync or personal history. In return, there is no barrier to first use and much less personal data to handle.

### 5. Measuring use while respecting privacy

To learn whether the product helps, the site uses privacy-friendly analytics and a small, fixed list of anonymous usage events, plus an optional star rating. Usage events and ratings contain no names, emails or free text, and detailed records are deleted after a short retention period.

*Trade-off:* less detail than standard product analytics, but enough to see which features are used, and a much smaller privacy footprint.

### 6. Every change is approved by the product owner

AI agents wrote the code, but I decided what went live. Every release candidate came with screenshots and recordings on desktop and phone, and I approved or rejected it before it went live.

## Challenges

- **Inconsistent source documents.** Syllabi differ in format and level of detail, and some are scanned documents. The content process had to turn all of them into the same set of facts, and handle missing or contradictory information explicitly.
- **Phones first.** Links shared on social media open inside the Instagram or Facebook in-app browser, so sharing and saving a summary had to work there too, not only in a regular browser.
- **Layout stability.** On slower phones, the summary page jumped while course details loaded. Fixing it required reserving space for content before it arrived and loading the main text font earlier. Preloading every font file was tested and dropped, because it delayed the first paint on slow connections. Layout shift fell from 0.658 to 0.020.
- **Keeping a test suite honest as the product grows.** Adding animation and a new home page broke some timing-sensitive end-to-end tests. One turned out to be a real bug (a window-resize event on an emulated phone could end the opening animation at once), and the others were flaws in the tests themselves. The fix in each case was to find the root cause, and not to retry until it passed.

## Quality

- **Unit tests:** 784 passing, covering parsing, validation, search, selection, sharing, the grading display and the yearbook placement.
- **End-to-end tests:** 1,186 Playwright cases across 20 spec files, run on desktop and phone profiles against the production build.
- **Accessibility:** automated axe scans of the live site, on desktop and phone, in light and dark mode, found no violations. The test suite also covers keyboard use, focus, contrast, touch targets and forced-colors mode. The site publishes an accessibility statement.

The site aims at Israel's accessibility standard (SI 5568, level AA) and WCAG 2.2 AA. With the device's "reduce motion" setting on, the opening is skipped and page transitions become instant. The published accessibility statement says plainly that it is not an audit by a certified accessibility specialist, and automated checks do not replace testing with assistive technology and with real users.

## How it was built

Development was AI-assisted from the first line. I used Claude Code to implement the product. A planning agent turned my decisions into precise task briefs, and a design agent proposed layouts for me to choose from. I owned the specification, the product and design decisions, content review, testing and what went live. About 175 commits over seven weeks (October 21 to December 9, 2026), with roughly 6,700 lines of application code and 15,000 lines of test code.

## Results

| | |
| :--- | :--- |
| Users in launch week | **2,000+** |
| Degrees | **13 → 21** |
| Reviewed and published courses | **238 → 797** |
| Layout shift (CLS) on the summary page | **0.658 → 0.020** |
| Opening animation | **6.6 s → 4.35 s** |
| Accessibility scans with violations | **0 of 24** |

Counts reflect the live site on December 11, 2026.

© 2026 Roei Omer. All rights reserved.
