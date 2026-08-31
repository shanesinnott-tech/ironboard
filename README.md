# Ironboard

A standalone WOD timer for CrossFit-style workouts. Runs entirely in the
browser (localStorage only, no backend) and installs to a phone home
screen as a standalone app.

Ships with 10 Hero WODs (Murph, DT, Randy, Nate, JT, The Seven, Badger,
Danny, Josh, Glen) and all 14 of the classic "Girls" benchmark WODs
(Angie, Barbara, Chelsea, Cindy, Diane, Elizabeth, Fran, Grace, Helen,
Isabel, Jackie, Karen, Kelly, Mary).

The timer engine supports four phase types, chained in any order:
- **run** — a cardio marker, tap when done
- **rounds** — fixed reps or a descending/ascending rep ladder (21-15-9
  style), with optional rest between rounds
- **amrap** — as-many-rounds-as-possible against a countdown, scored as
  rounds + partial reps at the buzzer
- **emom** — every-minute-on-the-minute, with an audio cue on each
  interval

Tapping a workout opens a **Customize** screen first — rounds, reps,
rep ladders, and AMRAP/EMOM durations are all editable there and are
remembered per workout for next time ("Reset to Rx" reverts to the
prescribed numbers). **Settings** has toggles for sound cues and
keep-screen-awake, plus a way to clear your logged history.

Deployed via GitHub Pages on every push to `main` (see
`.github/workflows/deploy.yml`).

More WODs can be added by extending the `WORKOUTS` array in
`index.html`.
