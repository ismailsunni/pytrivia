# PyTrivia

Archive of the Mentimeter quizzes played at Python Jogja (PyJogja) and related events, grouped by event, plus an insights page.

Live: https://ismailsunni.github.io/pytrivia/

- `questions.csv`: all questions, answers and votes (the `theme` column feeds the insights page)
- `events.csv`: one row per event with date (YYYY-MM-DD), type, location and Plus Code (linked to Google Maps)
- `index.html`: the site (Vue 3 from CDN, no build step): quiz list, per-event quiz pages, a sortable table of all questions, and insights

Preview locally: `python -m http.server`, then open http://localhost:8000.

## Media (images, code, links)

Some questions refer to a photo, poster or code shown on the slide. Put the file in `media/` (e.g. `media/9-8.py`, `media/3-5.jpg`, named `<quiz_no>-<question_no>`) and set the question's `media` column in `questions.csv` to the filename. Use a full URL for external references (e.g. an Instagram post). Separate several with ` | `.

- Images (`.jpg .png .gif .webp .svg`) are shown inline
- Other files (e.g. `.py`, `.txt`) are shown as a code block
- URLs are shown as a link
