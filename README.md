# poster · letter

love ayieeye ♥

A mobile-only, iOS-themed, minimalist poster-letter web app. Open `index.html` on a phone (or a narrow browser window) — no build step, no dependencies.

## Experience

1. **Lock screen** — a live iOS-style lock screen with the real time and date, and a frosted-glass notification: *"You have a letter waiting for you."* Tap anywhere to open.
2. **Letters** — an iOS large-title home screen with gradient poster cards. Tap a poster to read its letter.
3. **Reader** — an Apple Notes–style reading view with a collapsing navigation bar and a heart button that floats hearts up the screen.
4. **Us** — an iMessage-style thread of the first conversation, on its own tab.

## Design

- iOS design language: SF system font stack, iOS system colors, frosted-glass (backdrop-blur) navigation and tab bars, 0.5px hairline separators, large-title typography.
- Automatic **dark mode** via `prefers-color-scheme`.
- **Mobile-first and mobile-only**: safe-area insets for the notch and home indicator; on desktop the app stays locked to a phone-width frame.
- Minimalist: one self-contained HTML file, no frameworks, no images — everything is CSS gradients and inline SVG.

## Make it yours

All the words live in the `LETTERS` array at the top of the `<script>` block in `index.html` — edit the titles, paragraphs, and sign-offs there. The chat bubbles are plain HTML in the `#tab-us` section.
