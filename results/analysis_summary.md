# Automated Respiratory Activity Analysis — Run Summary

## Dataset
- WAV files discovered: 40
- WAV files processed successfully: 40
- WAV files with processing errors: 0
- Participants found: P01, P02
- Conditions found: excercise_planks, excercise_squats, jumping_jacks, rest

## Participant-condition results

| Participant | Condition | Recordings | Mean estimated RR (bpm) | SD (bpm) | CV (%) |
|---|---|---:|---:|---:|---:|
| P01 | excercise_planks | 5 | 22.31 | 2.00 | 8.97 |
| P01 | excercise_squats | 5 | 25.86 | 1.50 | 5.78 |
| P01 | jumping_jacks | 5 | 25.03 | 8.76 | 34.98 |
| P01 | rest | 5 | 23.92 | 1.42 | 5.96 |
| P02 | excercise_planks | 5 | 23.43 | 0.95 | 4.04 |
| P02 | excercise_squats | 5 | 20.36 | 1.17 | 5.76 |
| P02 | jumping_jacks | 5 | 17.71 | 0.46 | 2.62 |
| P02 | rest | 5 | 13.32 | 1.36 | 10.21 |

## Interpretation notes
- Respiratory-rate values are algorithmic estimates derived from the WAV signal envelope.
- Spectral and autocorrelation estimates are the primary methods.
- Automatically detected envelope peaks are supplementary algorithm outputs and were not manually verified.
- Five recordings per participant-condition are repeated trials, not five independent participants.
- With only two participants, results are descriptive and exploratory; do not make population-level significance claims.
- If the WAV files are microphone recordings, these results are not FEV1, FVC, FEV1/FVC, tidal volume or calibrated spirometry measurements.

## Output files
- `recording_manifest.csv`
- `recording_features.csv`
- `automatically_detected_envelope_peaks.csv`
- `participant_condition_summary.csv`
- `condition_summary_exploratory.csv`
- `change_vs_rest.csv`
- `processing_errors.csv`
- `plots/`
