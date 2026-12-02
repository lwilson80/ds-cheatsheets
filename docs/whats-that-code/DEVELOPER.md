# What’s that code?

A private, browser-based coding course for first-time learners. The home page offers a guided sequence and direct access to four tracks. Every lesson includes a worked example, two questions with explanations, and an editable, executable coding challenge. The playground supports independent practice. The video library links to one instructor-led resource per track.

## Curriculum and navigation

| Track | Novice · lessons 1–3 | Advanced · lessons 4–5 | Expert · lessons 6–7 |
| --- | --- | --- | --- |
| Python | Printing, variables, loops | Functions, composition | Recursion, memoization |
| SQL | Select, filter, sort | Group and count, inner joins | Outer joins and NULL, partitioned rankings |
| Data structures | Lists, stacks, dictionaries | Queues, adjacency lists | Breadth-first traversal, shortest unweighted paths |
| Algorithms | Linear search, maximum, bubble sort | Binary search, logarithmic growth | Dynamic programming, reconstructing a solution |

The guided path visits all four tracks at each level before moving up. Next lesson follows that order. Selecting a track opens its earliest unfinished lesson. The sidebar permits review and exploration at every level. A lesson earns completion after both correct quiz answers and a challenge run with matching output. The checker compares displayed values, so an equivalent output can pass through a different implementation.

## Implementation

| Path | Responsibility |
| --- | --- |
| dist/index.html, dist/style.css | Document shell, navigation landmarks, responsive layout, focus, reduced-motion and forced-color styles |
| dist/curriculum.js | Track metadata, video IDs, ordered lessons, tier boundaries, exercise answers |
| dist/app.js | Hash routing, guided progression, rendering, grading, storage, worker lifecycle |
| dist/runner.js | Run each submission in a fresh worker. Capture standard output, SQLite tables and execution errors. |
| dist/vendor/ | Bundled Skulpt and its standard library, sql.js and SQLite WebAssembly |
| tests/qa.html, tests/qa.js | Browser regression harness, sample solution edits, accessibility scans and layout checks |

Serve dist over HTTP or HTTPS as static files. No package installation or build is required for the app. A local example is `python3 -m http.server 8000 --directory dist`. Routes include `#home`, `#lesson/0/0`, `#lab` and `#videos`. Lesson route indices start at zero. The SQLite sample database resets on each run. The worker has an eight-second budget, and Python output has a size limit. The bundled Python interpreter supports the course examples and a subset of desktop Python.

Progress, draft code, and the last playground language live in localStorage under `camp-studio-v1`. Storage is specific to the browser and origin. Retain original track and lesson indices when extending the curriculum, or explicitly migrate stored keys. A storage write failure leaves progress available in memory for the current page session.

## Accessibility and browser support

The design target is WCAG 2.2 AA. Native links, buttons, selects, and a labeled textarea support keyboard interaction. A skip link reaches the main landmark. Route changes move focus into the main content and update the page title. The active page or lesson is exposed to assistive technology. Feedback and output use live regions. SQL results use table headers. Completion includes text, and reduced-motion and forced-color preferences have dedicated rules. The educational content is available as text independently of external videos.

Target current desktop and mobile browsers with JavaScript, Web Workers, and WebAssembly. The app serves its runtimes from the same origin. Browser storage is optional. Test mobile Safari, desktop Safari, Firefox, Chrome, and Edge on release, recording the actual browser, operating system, result and exceptions below. For iOS, include touch input, the onscreen keyboard, VoiceOver and both orientations. Automated scans cover a subset of accessibility criteria. Full conformance requires human evaluation.

## Reproduce the tests

1. From the source root, create a temporary copy of dist and copy tests/qa.html and tests/qa.js into its root.
2. Place the published axe-core 4.10.3 browser bundle there as axe.min.js. It is available from https://cdn.jsdelivr.net/npm/axe-core@4.10.3/axe.min.js.
3. Serve the temporary directory with any local static HTTP server and open /qa.html. Keep test assets out of the release directory.
4. Wait for FINISHED. The harness runs each starter program and its edited reference solution in the real application worker, compares solution output, and checks both quiz keys. It scans home, a Python lesson, an expert SQL lesson, playground, and video library at 320 and 1280 CSS pixels. Layout checks compare the root scroll width to the viewport. Axe uses WCAG A and AA rule tags through 2.2.
5. Repeat in each target browser. Manually follow a lesson using only the keyboard, verify feedback with a screen reader, check focus order, zoom and reflow, and confirm draft and completion persistence after reload. Record pending checks separately.

## Release and test history

| Date | Features and maintenance | Verification and outstanding coverage |
| --- | --- | --- |
| 2026-12-02 · Initial release | Four introductory tracks, 12 lessons, editable Python and SQL playgrounds, four YouTube resources, browser-local progress. | Chrome preview ran a Python print statement and a SQL query against all three seed rows. |
| 2026-12-02 · Progressive curriculum | Renamed Code Camp to What’s that code?. Added 16 lessons, 48 exercises, tier-aware navigation, dynamic progress totals, route titles, skip navigation, focus management, table header scope, narrow-screen and forced-color styles. Original lesson IDs retained. | Chrome preview passed 28 starter executions, 28 reference solutions and 56 quiz-key checks. Five representative routes at each of two widths produced zero axe violations under the selected tags and zero horizontal-overflow findings. JavaScript syntax checks passed. Physical iOS, Safari/WebKit, Firefox, Edge and assistive-technology sessions remain unverified. |

## Keeping this document current

For every feature or testing change, append a dated entry covering behavior, affected components, test scope, verified results, regressions and outstanding checks. Update the relevant implementation and reproduction instructions. Preserve earlier results as historical observations. Keep the GitHub copy at lwilson80/ds-cheatsheets, docs/whats-that-code/DEVELOPER.md. The scheduled review compares published source and test revisions with this history and updates the GitHub copy when changes are found.
