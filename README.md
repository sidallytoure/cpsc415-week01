# Lyrics Trainer: Sonnet 18

A memorization trainer that shows Shakespeare's Sonnet 18 one line at a time.

## How to run it

Open `index.html` in a browser (double-click it in Finder). No server, install, or internet connection is needed. The poem from `lyrics.txt` is embedded in the page.

- **Next** shows the following line. After line 14 it wraps back to line 1.
- **Previous** shows the line before. On line 1 it stays on line 1.
- The counter shows "Line N of 14". Both buttons work with Tab and Enter.

## Harness and model

- **Coding agent (harness):** Claude Code, running in the VS Code extension.
- **Model:** Claude Opus 5.5 (`claude-opus-5-5`), via my Claude account, not through `orclaude` and OpenRouter as the setup guide describes.
- **The app itself** makes no model calls. It is a static HTML/CSS/JavaScript page. The model was only used by the agent to write the code.

## My change: a Previous button

I added a Previous button that goes back one line and stays on line 1 instead of wrapping to line 14.

Why I wanted it: when I misread a line I wanted to go back to it without cycling through all 14.

## One correction or clarification

Before editing, the agent asked whether Previous should stay clickable on line 1 (and do nothing) or be disabled. It recommended clickable, because a disabled button drops out of the Tab order, which can confuse keyboard users, and I approved that. The boundary behavior was settled before any code was written.

## One thing I can explain in the code

The wraparound in the Next handler (`index.html`, the `nextButton` click listener):

```js
index = (index + 1) % lines.length;
```

`index` is zero-based, so line 14 is `index = 13`. `%` gives the remainder after division, so `(13 + 1) % 14` is `0`, the first line. For any other line the remainder is just `index + 1`. The Previous handler deliberately does not use `%`. It checks `if (index > 0)` so line 1 stays put.

## Checks

See `CHECKS.md`. Most checks were run by the agent in headless Chrome and are labeled *(agent)*. The keyboard check was done by hand.

## Usage evidence

Unavailable: this session ran on Claude Code with my Claude account, not OpenRouter, so there is no OpenRouter activity record for it.

## Remaining problems

None known. Note: I used Claude Code directly rather than the `orclaude` / OpenRouter route from the setup guide.
