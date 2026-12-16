# Makerspace for Writing

A team peer review web app built for the NTU URECA project SoH26060, *Makerspace for Writing: From Turnitin LMS to a Vibrant Peer Review Community* (supervisor: Dr Chia Weiting Joanne).

Reviewers highlight a phrase in a teammate's essay and pick a language shortcut, such as subject-verb agreement. Instead of fixing the error, the shortcut opens a critical-thinking question (based on the Paul-Elder elements of thought), and the reviewer writes a question back to the writer. Writers edit their essay directly, reflect on each question, and track their repeated patterns on a dashboard.

## Features

- **Team Essays:** every essay in the team, with a side menu of 10 language shortcuts (hover for an explanation, or press 1 to 0).
- **My Essay:** edit directly with autosave, Google Docs-style version history with a draggable timeline and tracked changes, and import/export (.docx or .txt in, .txt out).
- **Questions close themselves** when the writer revises the tagged phrase, or the writer can mark them as addressed after reflecting.
- **Dashboard:** open and addressed questions, repeated error patterns, team overview, and which elements of thought the team's feedback points to.
- **Supervisor view:** switch to Professor in the account menu for a team dashboard and a CSV export of all activity.
- **ESL help:** explain a highlighted word, plain-English explanations of each error, and sentence starters for reviewers.

## Running it

It is one static file with no build step. Open `index.html` in a browser, or serve the folder with GitHub Pages.

Data is saved in the browser's local storage, so each person sees their own copy. Use the account menu (top right) to switch between team members, or to reset the demo data.

## Changing the content

The team, essays and shortcuts are plain arrays near the top of the `<script>` in `index.html`: `PEOPLE`, `ESSAYS`, `SHORTCUTS` and `SEED` (sample questions).

## Notes

See [NOTES.md](NOTES.md) for design assumptions to confirm and what a real pilot would need.
