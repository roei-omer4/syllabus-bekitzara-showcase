# Case study: Syllabus Bekitzara

How a recurring student problem became a live product that students use to plan their semester. For the overview, screenshots and demos, see the [README](../README.md). The product is live at [syllabus-bekitzara.netlify.app](https://syllabus-bekitzara.netlify.app).

**Role:** Creator and Product Lead · **Platform:** web, Hebrew, mobile-first

## The problem

Each course at Ben-Gurion University has a long official syllabus. At the start of a semester a student needs only a handful of facts from each one:

- Is attendance required?
- How is the final grade built?
- How much homework and project work is there, and in what team size?
- What accommodations exist for students called up for reserve duty?

Finding those answers means opening several long documents and comparing them by hand. Students ask the same questions in group chats every semester, and some discover the rules only after the semester has started.

## Who it is for

Students choosing or planning their courses. The product is in Hebrew and designed mainly for phones. Students who serve in the reserves are an important group, because accommodation rules differ from course to course.

## The goal

Give students a fast, reliable way to see the key facts for all their courses in one place.

## From launch to a full catalogue

The first launch covered a smaller set of degrees. It already had search, course selection, one combined summary, sharing, saving for offline use and printing. The next step was to grow it into the place where a student can look up any course in their degree.

Today the product covers more than 20 degrees and more than 800 courses, grouped by faculty.

### Coverage that follows the degree

Each degree lists the courses its official yearbook presents, including electives and courses taught by other departments, placed in the year they are normally taken. Placements are checked automatically, so a mistake is caught before a student sees it.

### A home page that stays simple as it grows

With more than 20 degrees, a flat list became long, especially on a phone. Several layout ideas were mocked up and compared on a phone and a laptop. The choice was to group degrees by faculty: on phones the groups start closed, and on larger screens they open side by side.

### A product with character

Each course got its own page, with smooth transitions between screens. The site also opens with a short branded animation of about 4 seconds, which was tuned over several rounds of recorded variants on desktop and phone.

## Key decisions and trade-offs

### Prepared, reviewed content

Every course summary is prepared and reviewed before it is published. Nothing is generated when a student opens a page. Adding a course takes more work up front, and in return every answer is consistent, can be checked against its source, and loads instantly.

### A review step before publishing

Course information goes through extraction, structuring, a plain-language summary, automated checks and a final review. Only courses that pass review appear on the site. Accuracy came before speed of coverage.

### Being open about gaps

Some syllabi leave out a fact or contradict themselves, for example about how the final grade is split. The summary says so and points the student to the official document, instead of choosing one version.

### No accounts

There is no sign-up. A student's course selection stays on their own device, and a summary can be shared through a link. There is no cross-device sync, but there is also no barrier to first use and very little personal data to handle.

### Measuring use while respecting privacy

The site uses privacy-friendly analytics and a small set of anonymous usage events, plus an optional star rating. No names, emails or free text are collected.

### Product ownership

AI agents wrote the code, and every product and design decision, and every release, was reviewed and approved before going live.

## Challenges

- **Inconsistent source documents.** Syllabi differ in format and level of detail, and some are scanned. The content process turns all of them into the same set of facts, and handles missing or contradictory information openly.
- **Phones first.** Links shared on social media often open inside an in-app browser, so sharing and saving had to work there too.
- **Layout stability.** On slower phones, the summary page used to jump while course details loaded. The fix made the page stay still while it loads.

## Quality

The product is covered by more than 1,000 automated tests, on desktop and phone, including accessibility checks for keyboard use, focus, contrast and touch targets. Automated scans of the live site found no accessibility issues. The site aims at Israel's accessibility standard and WCAG AA, and publishes an accessibility statement.

## How it was built

Development was AI-assisted from the first line, with Claude Code writing the code, a planning agent turning product decisions into task briefs, and a design agent proposing layouts. I owned the specification, the product and design decisions, content review, testing and what went live.

## Results

| | |
| :--- | :--- |
| Degrees covered | **20+** |
| Courses summarized | **800+** |
| Automated tests | **1,000+** |
| Accessibility issues found in automated scans | **none** |
