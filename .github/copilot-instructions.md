# Copilot instructions

## Architecture

Astra is an untimed, ten-question space exploration quiz implemented in the root `index.html`. HTML, CSS, SVG artwork, the data-URI favicon, question data, and JavaScript all live in that file.

- The bottom-of-page JavaScript runs in a strict-mode IIFE. `questions` contains objects with `category`, `question`, `options`, `correct`, and `explanation`; `correct` is a zero-based option index.
- `questionIndex`, `phase`, and `answers` drive the flow: `answering` -> `feedback` -> the next question or `results`. `renderQuestion()`, `checkAnswer()`, and `showResults()` manage these transitions.
- `answers` stores one selected index per checked question. `getScore()` derives the score from those answers; the results statistics and flight log use the same data. State stays in memory and resets on reload or replay.

## Project rules

- Preserve the single-file, offline application. Keep styles, scripts, artwork, and fonts self-contained; do not introduce dependencies, external asset requests, or a required server.
- Keep ten questions with four choices each. Update question content in `questions`, preserving its schema and the correct answer index.
- Score an answer once, disable the answer fieldset after checking, and wait for explicit advancement. Keep the submit button disabled until an option is selected.
- Clone `#option-template` for answer choices and use DOM creation plus `textContent` for dynamic content. Use `hidden` to switch views; retain the CSS override that keeps hidden elements out of flex/grid layouts.
- Preserve native radio groups, fieldset/legend labels, the briefing dialog, and the flight-log details element. Keep `#live-status` announcements, visible correctness text, and heading focus on question changes, results, and replay.
- Reuse the `:root` color/easing variables and existing responsive breakpoints. Feedback motion is enabled by pointer clicks (`event.detail > 0`), not keyboard activation; reduced-motion mode uses only a short opacity fade.
- Keep the Astra wordmark, accessible labels, page title, and embedded galaxy favicon consistent when changing branding.

## Run and verify

- Open the root `index.html` directly through a `file://` URL, using the VS Code integrated browser when available.
- For a single-question check, select an option, activate **Check answer**, and verify the score, explicit correct/incorrect feedback, explanation, and locked choices.
- For scoring or navigation changes, finish a run with mixed correct/incorrect answers. Verify final totals, accuracy, all ten flight-log entries, and that **Explore again** resets the score, progress, selection, and review.
- For interface changes, check narrow layouts at 320px and desktop widths, keyboard navigation, Escape dismissal of the briefing, and reduced-motion behavior.
