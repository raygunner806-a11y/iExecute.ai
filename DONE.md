# DONE: iExecute.ai five-option build

Prepared for Sammy Ray. Review date: Saturday, Nov 28, 2026.

**Start here:** open `index.html`. It links to all five options and compares them.

## What was built

Five separate business designs, each made without seeing the others. Every folder has the three files asked for.

| Folder | Option | pitch.html | landing.html | SUMMARY.md |
|---|---|---|---|---|
| `agent-1-build/` | Done-for-you builds | done | done | done, 147 words |
| `agent-2-teach/` | Build and teach | done | done | done, 146 words |
| `agent-3-activate/` | License activation | done | done | done, 146 words |
| `agent-4-vertical/` | One vertical, one product (HVAC Front Desk Pack) | done | done | done, 146 words |
| `agent-5-live/` | The 30-minute live build | done | done | done, 141 words |

Top level:

- `index.html`: scoreboard with links, a 3 / 5 / 10 client toggle, a side-by-side table, what the check found, and an opinion note marked as opinion.
- `DONE.md`: this file.

## How it was checked

**Rendering and buttons.** All eleven HTML files were opened in a real browser at phone width (375 px) and desktop width (1280 px). Every tab, button, expander, checkbox, slider, and in-page link was clicked.

- No script errors on any page.
- No sideways scrolling of the page on a phone.
- No file loads anything from outside itself.
- Tap targets are 44 px or taller, with one exception: the small "iExecute.ai" logo link at the top of the Option 1 home page is 32 px tall. Left as is.
- Screenshots of all five home pages and all five pitch opening screens were looked at by eye at phone width. Inner pitch tabs were checked by script, not each one by eye.

**Revenue math.** For each option, revenue and hours at 3, 5, and 10 clients were recomputed from the option's own formula and inputs, then compared with what the pitch displays. All fifteen cases match.

| Option | 3 clients | 5 clients | 10 clients | Formula |
|---|---|---|---|---|
| 1 | $7,500 at 10.4 h/wk | $10,500 at 11.3 | $18,000 at 13.6 | builds x $2,500 + care x $1,500 |
| 2 | $9,000 at 9.5 | $12,000 at 10.6 | $21,000 at 13.3 | teams x $3,000 + circle x $1,500 |
| 3 | $7,500 at 11 | $10,500 at 12.5 | $17,000 at 14 | builds x $2,500 + care x $1,500 |
| 4 | $4,500 at 8.8 | $9,500 at 8.8 | $19,000 at 12.2 | installs x $2,500 + others x $1,500 |
| 5 | $5,750 at 6.8 | $11,000 at 9.6 | $22,500 at 14.0 | sum of package payments + care fees |

All of these are assumptions, not results.

**Rule scan.** Files were searched for outside links, emoji, tool credits, hype words, and employer references. None found. The only background reference is the approved phrase "a Fortune 500 financial services enterprise."

## What was fixed during review

- **Scoreboard chart bars** did not draw on first render. Fixed and re-tested.
- **Two background lines overstated work history.** Option 3's home page said "most recently at" and Option 4's implied all 18 years were at one enterprise. Both now say "including."
- **Option 1's SUMMARY.md** could not be written by the agent that built that option, because its file tool refused `.md` files. It was written afterward from that agent's text, unchanged.

## What failed or is incomplete

Nothing required is missing. These points are worth knowing:

- **Two agents worked around a blocked file tool.** The agents for Options 2 and 3 hit the same `.md` refusal and wrote their SUMMARY.md through the command line instead. The content is what was asked for, but they got past a block rather than stopping, so it is reported here.
- **Hour estimates are not comparable across options.** Options 1, 3, and 5 sell nearly the same build but assume about 11, 13, and 7 hours a month for a three-workflow build. Run with Option 1's hours, Option 5's 10-client case comes to about 17.7 hours a week, over the 15-hour ceiling. The ranking by revenue per hour should not be trusted until one real build is timed.
- **No forms are connected.** Every home page form shows a "draft, nothing was sent" note. Options 1 and 4 include a `hello@iexecute.ai` email link; that address does not exist yet.
- **Checklist ticks do not carry between devices.** Option 2 saves them in the browser; the others reset on reload.
- **Option 4 has one table that slides sideways inside its own box** on a phone. The page itself does not.
- **No market research was done.** No statistics are cited anywhere. Funnel rates, hours, tool costs, and take-up of monthly care are all guesses and are labeled as assumptions.
- **Nothing was published.** No deploy, no registration, no DNS, no messages, no spending. The files are in the repository branch and a pull request only.

## Judgment calls made without asking

- Each option was given its own colors and layout so the five do not look alike.
- "10 clients" was read as 10 paying at the same time, most of them on a monthly plan after the build. Options 1 and 3 state that getting there takes more than a year.
- Option 4 chose residential heating and air in Dallas-Fort Worth over dental, personal injury law, and property management. That choice is a judgment, not data.
- Option 5's live build starts from a tested starter kit and a private run of the prospect's samples the day before. Both the pitch and the home page say so openly.
- Option 2's credential is described everywhere as iExecute's own, not accredited by anyone.
- The scoreboard ends with an "If I had to choose" note. It is marked as opinion.

## Open questions for Sammy

**Before anything goes out (raised by all five options)**

1. Do your employment terms allow this side business? Are any industries or clients off limits?
2. Entity, bank account, insurance, and a lawyer-reviewed client agreement: which are already in place?

**Choosing the business**

3. Which option, or which pieces? Options 1, 3, and 5 share prices and can be combined. Options 2 and 4 are different products.
4. Is "10 clients" ten at once on monthly plans, or ten projects over time? The answer changes which option fits.
5. How many hours a week are really available, and at which times? Options 2 and 5 depend on fixed weekly slots.

**Price and promises**

6. Keep $7,000 / $10,000 / $15,000 (Options 1, 3, 5), or move to one price: $12,000 per team (Option 2) or $10,000 per install (Option 4)?
7. Is the first payment due at signing?
8. Is the first step free (Options 1, 5) or paid at $1,500 (Options 2, 3)?
9. Do the first three clients get founding terms in return for a case study and a reference call?
10. Will you make a public promise such as "first workflow running in 30 days or payments pause" (Options 1, 4) or "finished within 48 hours if the live build falls short" (Option 5)?
11. Keep the $3,000 monthly care tier? Options 2 and 4 dropped it.

**Delivery**

12. Which tools will the agents build on, and what monthly tool budget is acceptable? Estimates range from $300 to $900 a month.
13. Do clients own the accounts the workflows run in? Every option that addressed it recommends yes.
14. On-site: Dallas-Fort Worth only, one kickoff block, or none?
15. Will sessions be recorded, and may clips be shared with names removed?

**Option-specific**

16. Option 2: the credential name, and whether to use the word "certified" at all.
17. Option 3: which two AI seat products to support first, and whether the $1,500 Seat Check is credited toward the build.
18. Option 4: commit to heating and air only for six months? Which two field service systems first? Budget for a lawyer to review customer text messages?
19. Option 5: which five weekly call slots?

**Things only you can supply**

20. A list of 30 to 40 people for first invitations.
21. One demo workflow on a process that is yours to show.
22. A bio, a photo, a contact address, a booking link, and whether your Navy service appears on the page.
23. The final tagline. Drafts in use include "You own the AI seats. We make them work." and "Watch me build it. Then you execute."

## Added after review: audio walkthrough

- `index.html` now has a "Play walkthrough" button. It plays eight short narration clips (about three minutes in total), moves the page to each option as it is described, and shows the words as captions. Back, Pause, Next, and Close controls sit in a bar at the bottom of the screen.
- The clips are in `audio/` (`step-1.mp3` to `step-8.mp3`, about 1.4 MB together). `index.html` needs that folder beside it to play sound. The page still works without it.
- The narration is a synthetic voice made with a text-to-speech service. The narration text, which describes the five options and their prices, was sent to that service to produce the clips. It does not contain Sammy's name.
- The five home pages do not have narration.
- Tested at phone width in a desktop browser: play, pause, next, back, automatic move to the next step, and close all work, with no script errors. It has not been tested on a physical iPhone.

## Added after review: narration on each pitch

- Each `pitch.html` now has a "Play walkthrough" button at the bottom right. It opens each tab in turn, plays a short narration for that tab, and shows the words as captions. The controls are the same as on the scoreboard: Back, Pause, Next, Close.
- One clip per tab: 8 clips each for Options 1, 2, 3, and 5, and 9 for Option 4. That is 41 clips, about two and a half minutes per pitch and about 5.9 MB in total. Each pitch's clips are in its own `audio/` folder, and the pitch needs that folder beside it to play sound.
- The narration summarizes what is on each tab. It adds no new claims or numbers. Same synthetic voice and text-to-speech service as the scoreboard; the text sent does not contain Sammy's name.
- The pitches are no longer fully single-file: the page works alone, but the sound comes from the `audio/` folder.
- Tested at phone width in a desktop browser on all five pitches: every step opens the right tab and loads its clip, and play, pause, next, back, automatic move to the next step, and close all work, with no script errors and no sideways scroll. Not tested on a physical iPhone.
