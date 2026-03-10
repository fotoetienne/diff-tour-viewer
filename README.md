# Diff Tour Viewer

A web-based viewer that renders diff tours as an interactive, guided review experience.

## Usage

Open `index.html` in a browser. No build step, no server required.

Load a diff tour by:
- **Dropping** a `.md` file onto the drop zone
- **Pasting** markdown into the text area
- **Clicking** "Load Example" to see a demo tour

## Features

- **Spec-aware parsing** — extracts metadata (Goal, Range, PR), summary, walkthrough stops, diff hunks, verify checklists, and optional sections from the diff tour format
- **Guided navigation** — sidebar with section list, prev/next buttons, keyboard arrows
- **Progress tracking** — visited stops marked in sidebar, progress bar in header
- **Diff verdicts** — Accept or Flag each diff hunk individually
- **Interactive checklists** — verify items are live checkboxes
- **Persistent state** — checklist state, verdicts, and position saved to localStorage per tour
- **Resume** — reloading offers to resume from where you left off
- **Dark theme** — GitHub-dark inspired palette suited for code review

## Tech Stack

Single HTML file with embedded CSS and JS. CDN dependencies:

| Library | Purpose |
|---------|---------|
| [marked](https://github.com/markedjs/marked) | Markdown parsing |
| [highlight.js](https://highlightjs.org/) | Syntax highlighting for diff blocks |
| [DOMPurify](https://github.com/cure53/DOMPurify) | HTML sanitization |

## Future

- Side-by-side view: tour narration + actual diff
- Coverage validation: check that all changed files are mentioned
- Staleness detection: warn when the branch has moved past the tour's stated range
- IDE deep-linking (zed://, idea://) for local review
- GitHub integration: fetch tour from PR
