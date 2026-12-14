# Project notes

## Gym log (`gym/`)

`gym/index.html` is a standalone static workout tracker (no build step, data in
`localStorage`), published to GitHub Pages from the `gh-pages` branch by
`.github/workflows/pages.yml`. The UI is in Ukrainian; form-video searches are in
English. It is separate from the React/MobX app in `src/`.

The Workout tab has two places: Gym (arms and back, with a back-friendly mode that is
on by default) and Home (a core-and-glutes routine on a mat, no equipment).

## Training constraints for the gym log

This repository is public. Keep medical details (diagnoses, scan results, dates,
clinics) out of the repository, commit messages and the published page. Only the
training constraints below belong here.

The owner trains with lower-back restrictions. Any workout, exercise or advice
added to the app must respect them until the owner says they are lifted. These
are general guidelines chosen by the owner, not a doctor's prescription.

Goals:
- Strengthen core and glutes, stabilise the lower back.
- Gradually return to padel and normal loads.

Do not include:
- Axial loading: deadlifts, weighted squats, heavy lifts.
- Spinal flexion: crunches or sit-ups, bending with a rounded back, deep
  hamstring stretching.
- Impact and rotation: running, jumping, jerky movements, sharp trunk twists.
  Padel is on pause.
- Back extension under effort: keep any arching gentle.

Allowed now:
- Walking 30–60 minutes daily.
- Bird-dog, side plank, modified (McGill) curl-up, dead bug, glute bridge.
- Upper-body work with the torso supported (chest or back against a pad or
  bench), as in the app's back-friendly mode, which is the default.

Later, only while symptom-free: hip hinge and squats with light weight, farmer's
walk, swimming, cycling with a straight back.

Stop signals to keep visible in the app:
- Stop the exercise on pain, tingling or numbness in the buttock or below the
  knee, during the exercise or the next morning.
- See a doctor urgently on weakness in the foot or leg, numbness in the groin
  area, or bladder or bowel problems.
