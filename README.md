# PyTrivia

Archive of the Mentimeter quizzes played at Python Jogja (PyJogja) and related events since 2024, kept as historical notes and future reference.

Live: https://ismailsunni.id/pytrivia/

- **Kuis**: all events; open one to replay its quiz and see how participants voted
- **Soal**: one table of every question, with search, filters (event, theme) and sorting
- **Insights**: stats per theme and event, plus the most creative, hardest, easiest and trickiest questions

## Files

- `index.html`: the whole site (Vue 3 from CDN, no build step)
- `events.csv`: one row per event: `quiz_no`, `quiz_title`, `date` (YYYY-MM-DD), `location`, `plus_code` (linked to Google Maps)
- `questions.csv`: one row per question, exported from Mentimeter, plus these hand-filled columns:
  - `theme`: groups questions on the Soal and Insights pages
  - `creative`: a short reason; non-empty marks the question as "Paling kreatif" in Insights
  - `media`: see below
- `og.png`: link preview image

Event names follow `<Event> <Year>` for yearly events (Syawalan, Bancakan, PyCon APAC) and `Kopdar <Month> <Year>` for meetups. Use the same `quiz_title` in both CSVs.

## Adding a new quiz

1. Append the questions to `questions.csv` with the next `quiz_no` (correct answers must match an option's text exactly)
2. Add the event to `events.csv`
3. Push; GitHub Pages deploys it

Preview locally: `python -m http.server`, then open http://localhost:8000.

## Media (images, code, links)

Some questions refer to a photo, poster or code shown on the slide. Put the file in `media/`, named `<quiz_no>-<question_no>` (e.g. `media/9-8.py`, `media/3-5.jpg`), and set the question's `media` column to the filename. Use a full URL for external references (e.g. an Instagram post). Separate several with ` | `.

- Images (`.jpg .png .gif .webp .svg`) are shown inline
- Other files (e.g. `.py`, `.txt`) are shown as a code block
- URLs are shown as a link

## Analytics

Page views are tracked with Umami, sharing the website ID of ismailsunni.id.
