# Overview

The purpose of this page is to organize the cleaning process of EEG papers that used 64 Electrodes to investigate resting-state EEG in adults. The idea is to see what cleaning aspects are shared in common across studies and what are not. This will serve as a template which can slightly be altered if papers answering a specific research question deviate from this. 

## Key Words

These words were placed into Google Scholar.

- Adults
- Adolescents
- Resting-State EEG
- Eyes Open
- Eyes Closed
- 64

## Scally et al., 2018

Only 'upper' alpha was analyzed

- 64 Electrodes
- 5 minutes eyes-closed
- Reference Cz
- Filtered between 1-40 Hz
- Down sampled 200 Hz
- Noisy channels removed from visual inspection
- 2 second epochs (0% overlap)
- 100 uV threshold for rejection
- Must have 75 epochs (50% of the data)
- Re-referenced to common average


## Rogala et al., 2020

'The power spectrum of four canonical EEG bands (theta, 4–7 Hz; alpha, 8–12 Hz; beta-1, 13–21 Hz and beta-2, 22–29 Hz) was calculated individually for each electrode (averaged over trials) for each sliding window'

- 64 Electrodes
- 2 minutes eyes-open
- Referenced FCz or Cz
- Re-referenced to FCz
- Electrodes positioned on the 10-20 system
- 0.5 - 70 Hz bandpass filtering
- baseline correction
- ICA to remove eye-blinks
- Needed at least 90 seconds (75%) of the data for analysis

## Moezzi et al., 2019

'We constructed the functional connectivity matrices for each participant using imaginary coherence (
[Bastos and Schoffelen, 2016b](https://www.sciencedirect.com/science/article/pii/S030645221930613X#bb0055)
) in standard frequency bands delta (1–4 Hz), theta (4–8 Hz), alpha (8–13 Hz), beta (13–30 Hz) and gamma (30–45 Hz)'

- 64 Electrodes
- 3 minutes Eyes-Open
- 10-10 position
- low pass 553 Hz (wtf)
- 'referenced' to the average of all electrodes
- Impedance kept below 5 k0hms
- EEG segmented into 1 second
- Data filtered using Hamming Window (1-45 Hz)
- Rejected segments larger than 100 uV
- ICA for eye blinks and 'scalp muscle activity'
- 'interpolated using super-fast spherical interpolation.'

## Snyder et al., 2021

- 64 channels actiCap
- 3 minutes Eyes-Closed
- Electrodes arranged in 10-20 system
- Reference at FCz and ground at AFz
- Impedance left lower than 10 kOhms
- Filtered from 0.1 - 200 Hz
- Notch filtered at 60 Hz
- Band pass filter of 1-50 Hz (Butterworth Filter)
- 2 second epochs (not overlapping)
- 90 epochs per participant
- Bad channels and epochs removed using Field Trip
- Interpolated bad channels
- 'average number channels/epochs removed, 0.8/10.4, per subject'
- ICA to remove muscle noise
- re-referenced to common average


## References

Scally, B., Burke, M. R., Bunce, D., & Delvenne, J. F. (2018). Resting-state EEG power and connectivity are associated with alpha peak frequency slowing in healthy aging. Neurobiology of aging, 71, 149-155.

Rogala, J., Kublik, E., Krauz, R., & Wróbel, A. (2020). Resting-state EEG activity predicts frontoparietal network reconfiguration and improved attentional performance. Scientific reports, 10(1), 5064.

Moezzi, B., Pratti, L. M., Hordacre, B., Graetz, L., Berryman, C., Lavrencic, L. M., ... & Goldsworthy, M. R. (2019). Characterization of young and old adult brains: An EEG functional connectivity analysis. Neuroscience, 422, 230-239.

Snyder, D. B., Schmit, B. D., Hyngstrom, A. S., & Beardsley, S. A. (2021). Electroencephalography resting‐state networks in people with Stroke. Brain and behavior, 11(5), e02097.