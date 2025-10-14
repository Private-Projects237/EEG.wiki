# Overview
This wikipage will be following the [cleaning and processing resting-state EEG](https://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_cleaning/) guide on FieldTrip. The code is inspired closely by the pipeline published by Cheveigne & Arzounian (2018) which covers:
- Robust detrending
- Rereferencing
- Outlier detection
- Inpainting for multichannel data

Here we will do a more general pipeline with the following sequence. This should work for most rsEEG data:
- 1. discard pathological channels for which there is no useful signal
- 2. apply robust detrending to each channel
- 3. detect and interpolate temporally-local channel=specific glitches
- 4. robust reference
- 5. project out eye artifacts (e.g., using ICA or DSS)
- 6. fit and remove, or project out, 50 Hz and harmonics
- 7. project out alpha activity, etc.
- 8. apply linear analysis techniques (ICA, CSP, etc.) to further isolate activity of interest.

# Part 1: Reading in the data



