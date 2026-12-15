# Space quiz

## Running and checking

- Open `index.html` directly in a browser using a `file://` URL. Keep the app functional without a server or dependencies.
- For a single-question smoke check, select Yuri Gagarin on question 1: the score becomes 1, progress becomes 1/10, green feedback appears, and all answers lock. Reload and select Neil Armstrong: the score stays 0, the selected answer shakes red, and Yuri Gagarin is highlighted as correct.
- For the full flow, complete all 10 questions, check the results score and emoji, then use Play again to verify reset. Results reactions change at scores 4, 7, and 10.
- Check actual Tab/Shift+Tab and Enter/Space navigation when browser tooling supports it. Programmatic focus and `.click()` checks do not verify real keystrokes.

## Application structure

- `index.html` contains the entire app: inline CSS, static quiz/results markup, question data, and plain JavaScript DOM handlers. Keep changes self-contained; do not introduce a framework, external assets, or network requests.
- `questions` contains 10 entries with `question`, four `answers`, a zero-based `correct` index, and an explanatory `fact`.
- `current`, `score`, and `answered` are in-memory state. `renderQuestion()` builds answer buttons; `selectAnswer()` locks answers, updates score/progress, and reveals feedback. The Next handler advances or reveals results; restart resets state.

## Project-specific rules

- Preserve the centered 550px maximum-width column, 15px sans-serif body, and narrow-screen adjustments at 400px.
- Use the CSS custom properties in `:root` and the `prefers-color-scheme: dark` override for themed surfaces and text. The mission-control header intentionally stays dark in both themes.
- Respect `prefers-reduced-motion` for feedback, radar, and star-field effects. Decorative layers must not intercept pointer events or obscure readable content.
- Preserve native answer/action buttons, visible focus styles, polite live feedback, and progressbar ARIA values. Feedback must include text and symbols, not color alone.
- When a focused answer becomes disabled, move focus to Next. Advancing, finishing, and restarting focus the relevant heading with `tabindex="-1"`.
- Use `hidden` to switch quiz/results and action visibility. Keep score, progress width, ARIA progress, and restart state synchronized; prevent repeated scoring with the `answered` guard.
- Insert question and feedback text with DOM creation and `textContent`; reserve `innerHTML` for controlled interface markup.
- The question total also appears in static markup and results text. Keep those references consistent if the quiz length changes.
