# Quizzical

[Play Quizzical](https://quizzical-scrim.netlify.app/)

Build a multiple-choice quiz around a favourite subject or leave the category open for a mixed round.

![Quizzical start screen with question count, category and difficulty controls](quizzical-start.jpg)

## Play a round

- Choose 5, 10, 15 or 20 questions, then set a category and difficulty.
- Select an answer for each question. Answer choices are shuffled for every round.
- Check your score, review the answers and play again. A perfect score triggers confetti.

## How it works

React manages the quiz settings, selected answers and results. Axios fetches questions from the [Open Trivia Database](https://opentdb.com/). The app decodes HTML entities before displaying the answers.

## Run locally

With Node.js and npm installed, run

```sh
git clone https://github.com/iamtahirk/Quizzical.git
cd Quizzical
npm install
npm run dev
```

Open the local URL printed by Vite. To test a production build, run `npm run build` followed by `npm run preview`.

**Built with** React, Vite, CSS, Axios, html-entities and react-confetti.

## Credits

A solo project from the [Scrimba Frontend Developer Career Path](https://scrimba.com/learn/frontend), suggested by [Bob Ziroll](https://github.com/bobziroll).
