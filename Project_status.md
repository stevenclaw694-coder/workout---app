# Project status

Last updated: 2026-12-21

## Done
- Original app: poster routines, set logging, rest timer, timed holds, HIIT timer, exercise library, history, backup export/import.
- PR #1 (merged): custom workout builder (sets, reps/range/max or timed, reorder, edit, delete), copy of built-in routines, Quick workout, add/remove exercises and edit target reps mid-workout, custom exercises (create, rename, delete), End now & save / Discard, session shows "ended early", History list/calendar toggle, CSV export, JSON backup now includes custom workouts and exercises.
- Skip exercise mid-workout: one "Skip exercise" link, nothing else about the running workout changed (not recorded; session shows what was skipped). Doing a set on a skipped exercise un-skips it.
- Edit button on every workout page: drag the ⋮⋮ handles to reorder before starting. Custom workouts save the order; built-in ones store an order override (included in backup) with Reset order. Builder also uses drag handles.
- Edit mode on a saved workout has "Edit name, sets & exercises" and "Delete workout" (they existed but were buried at the bottom of the page).
- Colored phase screens are now the default for Start workout and Quick workout (`#/workout`): get ready / work / rest, tap Set done (timed holds count down), log weight and reps during rest. Bottom links: Skip exercise, Edit exercises (opens the black list screen at `#/workout/edit`, which has a Timer button to go back), End workout. HIIT timer unchanged.

- Treadmill log (`#/treadmill`, card on the Workouts tab): enter date/time, minutes, distance (mi/km), incline %, avg speed (auto if blank), calories, notes. Saved to History as a `treadmill` session, viewable/deletable, included in the JSON backup (it lives in history) and CSV (new Distance, Distance unit, Incline, Avg speed, Calories, Notes columns).
- HIIT timer runner ("Start with HIIT timer" on a workout) now has Skip exercise and Edit exercises links like the normal workout screen. Edit lets you add/remove sets, remove an exercise, or add exercises mid-run; remaining time updates. Skipped exercises show in the saved session.

## In progress / to verify
- New this round, check on the phone: drag reorder with a finger, skip, edit/delete of the test workout.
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
