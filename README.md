# Call Break Scorekeeper

A little scorekeeper for Call Break (also called Lakdi / Judgment by some
tables), built for four friends around one phone. No accounts, no server,
no ads — just open it, type your names (or don't), call your bids, and let
it do the maths while you argue about who overcalled.

It started as a Figma design and grew, screenshot by screenshot and voice
note by voice note, into the playful thing it is now: bouncing suit
characters, game sounds, a background deck drifting behind everything, and
a champions screen that is kind to the winner and gently rude to last place.

## The rules we play by

These are the house rules baked into the app:

- Four players, 13 cards each, spades are trump.
- Everyone calls a bid between **1 and 8** before the round. No nil bids.
- Make your call and you score your call, plus **0.1 for every extra trick**.
  Call 3 and win 5, that's 3.2. Extra tricks never fail you.
- Miss your call and you lose the whole call. Call 4, win 3, that's −4.0.
- Call 8 and make it exactly: **8.0**, no bonus. (There's an optional
  "made 8 wins the match" toggle in setup if your table plays that way;
  it's off by default.)
- No spade in hand, or no Jack/Queen/King/Ace at all? That's a redeal.
- A match is **5 rounds** by default (3 or 10 if your table insists).
- Bids start at **1**, the minimum call.
- Total bids under 9? Someone has to raise, or redeal. Exactly 9? Raise,
  redeal, or distribute +0.1 to everyone and end the round there.
- If, before the final round, every player has picked up at least one
  minus score somewhere along the way, the app pauses and asks:
  continue, or restart the match?
- Tricks won in a round always add up to 13, and the app will (politely,
  with a popup) stop you entering more.
- Tied at any position? You choose how to settle it: a coin flip
  (two-way ties), drawing cards in the app (shuffle, deal, reveal —
  highest card wins), drawing from a real deck and marking the winner,
  or sharing the rank. Confetti waits until it's settled.

Scores are kept in integer tenths under the hood, so 3.2 + 5.0 never turns
into 8.199999. Your match is saved on the device as you go, so a refresh
or an accidental back-swipe won't lose the game.

## What's in it

- **Swipeable name screens** — swipe or tap Next through the four players:
  Ace (spade), Love (heart), Spark (diamond) and Cloy (club). Leave a name
  blank and the character's name plays for you.
- **Gamified setup** — pick the number of rounds, who deals first, and
  whether a made 8 wins the match.
- **Bids and tricks steppers** with their own little up/down sounds.
  Tricks won start pre-filled at everyone's bid, because most rounds end
  that way and tapping from zero gets old.
- **Current / Overall** after each round — flip between an animated bar
  chart and a pen-and-paper-style score table (TOT row and all). The
  final round lands here too, with a **See the Champions** button.
- **Champions screen** — 1st is the Serene Strategist 🥇, 2nd the Great
  Gambit 🥈, 3rd the Steady Finisher 🥉, and 4th the Lousy Loserrr 🧦.
  Share the result as text from the round share button, or open the
  full game history table from the champions screen.
- **Sounds, no music** — button clicks, steppers, a game-start moment,
  and one trumpet fanfare with the champions confetti. Background music
  was tried and scrapped; sound effects stayed. Toggle them from home
  or the hamburger menu; your choice sticks.
- **A deck in the background** — cards drifting at about 28%
  opacity, there to set the mood, not to distract from the score. It sits
  still if your device prefers reduced motion.

## Running it

Everything lives in a single `index.html` — fonts and characters are
embedded, and there are no external requests, so it works offline.

- **Simplest:** download `index.html` and open it in any modern browser.
- **To share with your table:** drop `index.html` on any static host
  (GitHub Pages, Netlify, Vercel, an S3 bucket, a Raspberry Pi — dealer's
  choice) and send everyone the link.

That's the whole deployment story. One file, no build step, no
dependencies to install, nothing to configure.

## Design

The UI was designed in Figma first, then built to match it page for page:
[Call Break Scorekeeper on Figma](https://www.figma.com/design/UqVuSv2ss76zEg39vfRbLl/Untitled?node-id=0-1&p=f&t=2XIePMBxxgENFfQU-0)

If you're an LLM (or a human) picking this project up: the app is plain
HTML, CSS and JavaScript in `index.html`. State lives in one object,
screens render from it, and scores are derived from the recorded rounds
rather than stored as running totals — so editing a past round just works.
Start from the scoring function (`won >= call ? call * 10 + (won - call)
: -call * 10`, in tenths) and everything else follows from there.

## A note on the font

The chunky display font is **Mind Boggle DEMO**, which is a personal-use
demo font. It's lovely, but if you want to use this commercially, swap it
(and check the other bundled fonts/art) for something licensed for that.
Digits are rendered in Cherry Bomb One, because the demo font is missing
4, 5 and 8 — which, for a scorekeeper, felt like a problem worth fixing.

## Licence

MIT — use it, fork it, restyle it for your own table. See
[LICENSE](LICENSE). Just keep the copyright notice, and mind the font
note above.
