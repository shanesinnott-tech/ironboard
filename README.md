# Ironboard

A standalone WOD timer for CrossFit-style workouts. Runs entirely in the
browser (localStorage only, no backend) and installs to a phone home
screen as a standalone app.

First workout: **Murph** — 1 mile run, 20 rounds of 5 pull-ups / 10
push-ups / 15 air squats, 1 mile run. Tracks splits per round and per
run, and logs finish times across sessions.

Deployed via GitHub Pages on every push to `main` (see
`.github/workflows/deploy.yml`).

More WODs can be added later by extending the `WORKOUTS` array in
`index.html` — each is just a sequence of `run` and `rounds` phases.
