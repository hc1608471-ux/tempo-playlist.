# Tempo — continuously accelerating playlist

Tempo is a playlist-generation project for a continuous, progressively faster running experience.

## Confirmed requirements

- First track is the baseline; do not alter its playback speed.
- Every following track targets a final BPM 3.02% above the previous track's final BPM.
- The progression is continuous: no stages, plateaus, resets, or deliberate slowdowns.
- Opening sequence should cover roughly two minutes of waking, getting ready, stretching, and jogging in place.
- The main playlist should run for at least 90 minutes after playback-speed adjustments.
- Prioritize familiar music from the user's listening and recent listening history.
- The main taste profile excludes AJR. For this Tempo-specific secondary profile only, add a 3% AJR influence from the user's overall AJR listening profile. This is a profile weighting, not a requirement that 3% of tracks be AJR.
- Match musical taste first, then test whether each track can tolerate its required playback speed without unacceptable quality loss.

## Tempo calculation

For track 1:
`target_bpm_1 = original_bpm_1`
`speed_multiplier_1 = 1.0`

For every subsequent track:
`target_bpm_n = previous_final_bpm * 1.02`
`final_bpm_n = target_bpm_n * 1.01`
Thus:
`final_bpm_n = previous_final_bpm * 1.0302`

Use full precision for calculations; round only for display. Per-track playback multiplier:
`speed_multiplier = target_bpm / original_bpm`

The 1.02 and 1.01 steps are sequential, not additive. Their combined increase is 3.02%.

## Accuracy and export rules

- Do not invent song titles, versions, Spotify IDs, BPM values, or durations.
- Record original BPM source and confidence for each selected track.
- Prefer exact Spotify track IDs / ISRCs for matching.
- Compute adjusted runtime from original runtime divided by playback multiplier (assuming playback speed scales duration proportionally).
- Preserve exact track order in every export.
- M3U8/XSPF/CSV exports carry track identity and order; they do not apply per-track Spotify playback-speed settings.
- Validate TuneMyMusic URL import behavior before claiming a hosted playlist file is importable.

## Profile separation

The user's main taste profile remains unchanged and AJR-excluded. The 3% AJR influence applies only to this Tempo playlist's secondary selection profile.

## Current status

Project scaffold initialized. The final track sequence is not yet published because exact track matching, original BPM, adjusted runtime, and playback-speed suitability must be validated before claiming the playlist is complete.
