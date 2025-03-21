## Proposed Cleaning Pipeline

1. Band-pass filter
2. Bad channel detection and interpolation
3. Artifact Subspace Reconstruction (ASR)
4. Re-referencing (e.g., average reference of mastoids)
5. Downsample
6. Independent Component Analysis (ICA)
7. ICLabel (for Artifact Component Rejection)


## Pipeline justification
It is very common to start with band-pass filtering first. We can then identify and interpolated bad channels followed by ASR. These steps were both presented by ChatGPT and deepseek. We can then re-reference, which basically redistributes noise across all electrodes more evenly. Once the data looks pretty clean, we can use ICA to differentiate artifact components from brain signal ones. Artifact components can then be removed manually or using some classification technique. 

## 1. Band-pass filter
We will use the `pop_eegfiltnew()` function and specify the low and high-pass filter options. 
- `lowcutoff` = 1
- `highcutoff` = 30

## 2. Bad channel detection and interpolation
There are **three parts to this step**. First we use the `clean_channels()` function, which is mainly used to identify channels that correlate poorly with their neighboring channels. 
- `correlationThreshold` = correlation threshold (recommend .6)
- `LineNoiseThrehold` = relates to line noise in channel (recommend default 4)
- `WindowLength` = time window (sec) to check correlations (recommend default 5)

Then we use the `detect_noisy_channels_segmented()` custom made function to identify channels that too often have very large amplitude spikes- more than would be expected for the channel to be meaningful.
- `segmentLength` = time window for calculating SD (recommend default 5)
- `thresholdMultiplier` = threshold for how many SD the average SD for all segments can be from the median of the average segment SD for all channels (recommend default 3)

Lastly, once the noisy channels have been detected, they need to be interpolated using the `pop_interp()` function.  

## 3. Artifact Subspace Reconstruction (ASR)
This is an advance method that removes transient and high-amplitude artifacts (e.g., eye blinks, muscle activity, etc) from EEG data. It does this by modeling "clean" EEG data, identifying and removing components that are likely to be artifacts and reconstructing the signal in the artifact-free subspace. We do this with the `clean_asr()` function. 
- `Cutoff` = the threshold of how many SD a time window's amplitudes or activity can be from clean EEG data used as a referenced (recommend 6)
- `WindowLength` = Length of the time window (sec) to detect artifacts- does this by computing and comparing variance of segments (recommend .5)
- `maxdims` = Sets upper limit of how much real non reconstructed data must remain (recommend .7)
- `ref_maxbadchannels` = Proportion of bad channels that can be in a time window to be counted as clean or a reference (recommend .15)
- `ref_tolerances` = Not important since we already took care of this- to identify bad channels 
- `ref_wndlen` = How much clean data must be present for a segment to be considered clean/reference (recommend 1)

## 4. Re-referencing
This is where all signals are recomputed relative to a new reference electrode(s). We can do this with the `pop_reref()` function. If we have more than 32 channels use whole-head reference if not use the two mastoids (TP9 and TP10). 

## 5. Downsample
While this is not doing any cleaning to the EEG data, it does speed up the ICA portion- which can be very useful now that we changed the parameters to make the ICA run slower but more accurate. We can downsample using the function `pop_resample()`
- `500` or `250` (the first produces better results but takes longer; 98% weight correlation vs 85% weight correlation)

## 6. Independent Component Analysis. 
This is a mathematical method that decomposes EEG signals into **independent components**, some that represent real brain activity and other that represents noise. It works by assuming that each EEG channel is a **linear combination** of underlying independent sources and it works best at a sampling rate of 250-500 Hz. Examples of artifact components are eye blinks, saccades (horizontal eye movements), muscle artifacts (high-frequency noise), heartbeats (pulse artifacts) and line noise. We can do this with the `pop_runica()` function. 
- `icatype` = determines what type of ICA to use (recommend 'runica'; if large dataset then use 'picard')
- `extended` = enables an extension to ICA so it can detect both Gaussian (brain) and sub-Gaussian (artifact) sources (recommend 1)
- `pca` = Reduces the number of dimensions before ICA (chan_num - interpolated_num - re-reference electrode num (1 for whole head) or rank(EEG.data))
- `lrate` = Sets the learning rate for ICA to separate components (recommend 5e-5)
- `maxsteps` = the number of iterations you allow for the ICA to converge- ICA stops if it does not converge in the specified number of steps (recommend 2000)
- `stop` = sets the error term needed to stop ICA (default and recommended is 1e-7)
- `verbose` = stops it from printing a status update from every iteration- slightly speeds up the process (recommend 'off')
 
Check your ICA components are consistent with: `corrcoef(EEG1.icaweights(:), EEG2.icaweights(:))`

## 7. ICLabel
We can now use an artifact component detecting classifier like ICLabel using the `iclabel()` function. This will create a new field that will contain a matrix where an independent component (each row) is split into probabilities of whether that component is brain based, eye artifact, muscle artifact, heart artifact, line noise, channel noise, or other. If the probability for one of the columns is .8 or higher, then the whole component will be identified as that artifact (unless it is the brain based column where the .8+ is present).
- `.8` = threshold to use for classifying a component as an artifact


Here are examples of artifacts that you could see in your data: [Common Artifacts during EEG recordings (NIH)](https://www.ncbi.nlm.nih.gov/books/NBK390358/)

## Testing the Pipeline on dry-EEG data from an ONR Neuroimaging Pilot

Here we will be testing several modified versions of the pipeline. We will be reporting the parameters used during the preprocessing pipeline, the effectiveness of the cleaning, and the proportion of files that were able to be usable as of result.

### Preprocessing Pipeline 1

| Parameters | Values |
|---------------------|
|  Band Pass Filter    | 1-30  |
| correlationThreshold | 0.65  |
|     |    |


