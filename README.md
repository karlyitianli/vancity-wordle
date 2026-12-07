# Vancity Wordle

A Vancouver-themed Wordle clone. One 5-letter word a day, six guesses, and every word in the list is a little piece of Vancouver: BARGE, BLENZ, GRIND, SAILS, MOIST...

Built as a single `index.html`. No frameworks, no build step, no dependencies. Open it in a browser and play.

## Features

- Daily word, flips at midnight Pacific (America/Vancouver)
- Classic green/yellow/gray feedback, on-screen and physical keyboards
- Hint button with a local clue for the day's word
- A Vancouver fact every time you win (or don't)
- Streaks and stats saved in the browser
- Emoji share grid

Live at https://karls.design/vancity-wordle

## Run it

Open `index.html` in any browser. Or serve it:

```sh
python3 -m http.server
```

## The word list

40 Vancouver-flavored 5-letter words, with a clue and a fact for each. Guesses are free-form (any 5 letters), the answer always comes from the list.

---

Vancouver rules: soggy guesses welcome.
