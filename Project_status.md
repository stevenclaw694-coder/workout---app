# Project status

Last updated: 2026-12-11

## Done
- Original app: poster routines, set logging, rest timer, timed holds, HIIT timer, exercise library, history, backup export/import.
- PR #1 (merged): custom workout builder (sets, reps/range/max or timed, reorder, edit, delete), copy of built-in routines, Quick workout, add/remove exercises and edit target reps mid-workout, custom exercises (create, rename, delete), End now & save / Discard, session shows "ended early", History list/calendar toggle, CSV export, JSON backup now includes custom workouts and exercises.

## In progress / to verify
- Deployed and confirmed working on the phone (Pages build finished, new features visible).
- Still worth a pass on the phone: end early, calendar, CSV export, backup export and import.

## Known limitations
- Custom exercises have no photos.
- Data is per browser. The JSON backup is the way to move it.
- Deleting a custom exercise removes it from saved workouts; old history rows keep the id as the name.
- No automated tests; changes were checked with a headless browser script.

## Ideas for later
- Rename or reorder custom exercise photos/notes
- Per-workout rest editing during a session
- Export the calendar or history as .ics
- Progress charts per exercise
