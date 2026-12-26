# Online Exam

A browser-only exam simulator in plain HTML, CSS and JavaScript, and an early learning project. A candidate signs in, reads the instructions, answers multiple-choice questions against a 30-minute timer, and gets a scorecard.

## Features

- Previous and next navigation, with a palette of all questions
- Mark a question for review
- Status for each question: answered, not answered or marked
- Scorecard after submission

## Run it

Open `frontend/index.html` in a browser. The demo accounts are listed in `frontend/js/script.js`.

## Limitations

There is no server. The accounts, questions and correct answers are all in the page's JavaScript, and the result is kept in the browser's local storage. That is fine for a demo and unsuitable for a real exam.
