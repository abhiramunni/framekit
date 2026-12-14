# Contributing to FrameKit

Thanks for helping people hang pictures straight.

## Ground rules

- FrameKit is one self-contained `index.html` — no backend, no signup, no
  build step. Please keep it that way.
- State lives only in `localStorage` under the `framekit_v1` key. Never send
  user data anywhere.
- Keep the warm editorial palette (ivory paper, espresso ink,
  bronze/amber/terracotta) and plain-language helpers on every screen.
- Inline SVG icons only; no pictographic emoji.

## Making a change

1. Edit `index.html` (and `README.md` if behaviour changes).
2. Run the QA suite: `node qa-test.js` — it must pass fully, with zero
   uncaught errors. Add assertions for any new maths, with hand-checked
   expected values.
3. Open `index.html` in a browser and check the wall canvas at desktop and
   mobile widths.
4. Describe the change and the hand-checked numbers in your pull request.

## Reporting bugs

Include the wall size, frame sizes, arrangement style and the numbers you
expected versus what FrameKit showed. A screenshot of the wall canvas helps.
