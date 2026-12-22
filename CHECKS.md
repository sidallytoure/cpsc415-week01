# Behavior checks

**How these were observed:** rows marked *(agent)* were run by the coding agent (Claude Code) in headless Google Chrome. It loaded a copy of `index.html` with a test script appended that clicked the real Next and Previous buttons and read the displayed line and counter after each step. They are not my own manual observations. The keyboard check cannot be reproduced reliably with a script, so I checked it by hand.

| Check | Expected | Observed | Pass/fail |
|---|---|---|---|
| Open or refresh the page | First line; counter 1 of 14 | *(agent)* "Shall I compare thee to a summer's day?"; Line 1 of 14 | Pass |
| Click Next once | Second line; counter 2 of 14 | *(agent)* "Thou art more lovely and more temperate:"; Line 2 of 14 | Pass |
| Continue to the last line | Last line; counter 14 of 14 | *(agent)* "So long lives this, and this gives life to thee."; Line 14 of 14 | Pass |
| Click Next at the last line | First line; counter 1 of 14 | *(agent)* "Shall I compare thee to a summer's day?"; Line 1 of 14 | Pass |
| Tab to Next, then press Enter | Button advances one line | (me, by hand) First Tab press went to the browser address bar instead of the page. After fixing focus (see Notes), Next got the outline and Enter advanced to Line 2 of 14 | Pass |
| My change: ordinary case (go to line 3, click Previous) | Line 2 shown; counter 2 of 14 | *(agent)* "Thou art more lovely and more temperate:"; Line 2 of 14 | Pass |
| My change: boundary case (on line 1, click Previous) | Stays on line 1; counter 1 of 14; no wrap to 14 | *(agent)* "Shall I compare thee to a summer's day?"; Line 1 of 14 | Pass |
| Extra edge case: Next past line 14, then Previous | Wraps to line 1, then stays on line 1 | *(agent)* Line 14 → Next → Line 1 of 14 → Previous → Line 1 of 14 | Pass |

## Notes

Keyboard check, initial problem: on my first try, pressing Tab moved focus to the browser's address bar, not the Next button. This was the browser's own focus behavior, not a bug in the app (Safari, for example, skips buttons on Tab unless Option+Tab is used or "Press Tab to highlight each item" is enabled). After clicking into the page / using the browser's tab-to-buttons option, Tab reached Next and Enter advanced one line.

No app failures observed. The extra edge case was added because all required checks passed.
