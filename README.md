# Vancouver Wordle

A Vancouver-themed Wordle clone. One 5-letter word a day, six guesses, and every word in the list is a little piece of Vancouver: BARGE, BLENZ, GRIND, SAILS, MOIST...

Built as a single `index.html`. No frameworks, no build step, no dependencies. Open it in a browser and play.

## Features

- Daily word, flips at midnight Pacific (America/Vancouver)
- Classic green/yellow/gray feedback, on-screen and physical keyboards
- Hint button with a local clue for the day's word
- Win and loss both end in a modal with the day's word; wins get confetti
- A Vancouver fact every time you win (or don't)
- Streaks and stats saved in the browser
- Dark mode, light/dark toggle in the header
- Self-hosted Phosphor icons, crow favicon

Live at https://karls.design/wordle (the old /vancity-wordle path redirects here).

## Run it

Open `index.html` in any browser. Or serve it:

```sh
python3 -m http.server
```

## The word list

365 Vancouver-flavored 5-letter words, one per day of the year, each with a clue and a fact. Guesses are free-form (any 5 letters, no dictionary check), duplicate guesses are rejected, and the answer always comes from the list.

---

Vancouver rules: soggy guesses welcome.
