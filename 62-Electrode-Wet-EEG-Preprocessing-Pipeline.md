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
- 



## References

Scally, B., Burke, M. R., Bunce, D., & Delvenne, J. F. (2018). Resting-state EEG power and connectivity are associated with alpha peak frequency slowing in healthy aging. Neurobiology of aging, 71, 149-155.

Rogala, J., Kublik, E., Krauz, R., & Wróbel, A. (2020). Resting-state EEG activity predicts frontoparietal network reconfiguration and improved attentional performance. Scientific reports, 10(1), 5064.