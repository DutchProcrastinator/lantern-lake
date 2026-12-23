# AGENTS.md

Ambient music generator. One self-contained page: `lantern-lake.html` (Web Audio, canvas, no dependencies, no build).

## Cold-Start Rules
- Read `HANDOFF.md`, `TASKS.md` and `DECISIONS.md` before exploring or editing.

## Structure (sections inside the script)
- `MOODS`: scale, chord roots, tempo and colours. `Engine`: mixer, reverb, echo, scheduler, harmony.
- `V`: how each voice sounds. `INST`: when each instrument plays. `TRIM`: loudness balance.

## Verification
- `Engine` accepts an `OfflineAudioContext`: call `place`, `on`, `play`, `tick(seconds)`, then render and check level, peak and NaN.
- Check the layout at 1280x800 and 375x812.
- Animation stops in a hidden tab, so don't wait on `requestAnimationFrame` in tests.
