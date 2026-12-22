# PyTrivia

Archive of the Mentimeter quizzes played at Python Jogja (PyJogja) and related events, grouped by event, plus an insights page.

Live: https://ismailsunni.github.io/pytrivia/

- `questions.csv`: all questions, answers and votes (the `theme` column feeds the insights page)
- `events.csv`: one row per event; fill in `date` to show it in the menu
- `index.html`: the site (Vue 3 from CDN, no build step)

Preview locally: `python -m http.server`, then open http://localhost:8000.
