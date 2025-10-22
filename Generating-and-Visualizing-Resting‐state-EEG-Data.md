# Overview

This guide will be showing code that will generate dummy resting-state EEG (rsEEG) data. We will be doing this by essentially generating amplitudes that will have a 1/f decay function. In addition, the vector of amplitudes that we will generate will also have a Gaussian in it to mimic alpha activity seen in the frequency domain of rsEEG. The goal in generating the rsEEG is to get a better feel for how EEG data works and this will all be done by using the FieldTrip framework. Meaning that the data structures we create and their fields will end up being compatible with FieldTrip functions and follow the same data saving format of saving data within cell arrays. For a brief review of EEG data structures and cell arrays within them visit: [Generating Dummy Data Compatible with FieldTrip](https://github.com/Private-Projects237/EEG/wiki/Generating-Dummy-Data-Compatible-with-FieldTrip)

Additionally, a major component will also be in how to **visualize** the EEG data since the EEG data itself is a matrix of a long list of numbers. Having ways to essentially summarizes information from channels and trials will be vital when deciding how much confidence we want to put into the signal representing brain activity rather than artifact.  

# Part 1: Generating clean rsEEG data

- The code is split into two parts. The first is specifying parameters to generate the signal. We are essentially creating EEG data from scratch- so we start by indicating how many channels there will be (`chanNum`), how long we want each trial to be (`len`), how many data points are within each second (`smpfrq`), and how many trials we want to generate (`trialNum`). With this information alone we have the main dimensional structure of the EEG data- what is next is just populating the matrix with values that will represent amplitude changes in voltage with time.

- With the information from the scalar parameters above (ex: `len`, `smpfrq`), we can use that information to obtain the **resolution frequency** and the **Nyquist frequency**- we can use this information to get a value for the max number of sine waves can create of different frequencies (Hz). 

- We then specify amplitude specific parameters. For this part to make sense, we need to describe how we plan on making the EEG data for each channel and trial combination. Essentially, we are beginning by thinking of EEG data in the frequency domain and then transforming that into the time domain. In the frequency-domain, we know that EEG amplitude (or power) decreases as a function of frequency in a non-linear fashion (1/f decay or **pink noise**). Additionally, this is more common in eyes closed rsEEG recordings than in eyes open. So basically, with this information we are fitting a function on the frequency data (a vector that increases from 0 to Nyquist) that will produce amplitudes (outcome) where they non-linearly decrease + have a small Gaussian inserted into the data. Thus, this essentially replicates an eyes closed rsEEG power spectra. The parameters to create this are `alpha` (the exponent on f in 1/f), `A_p` (the scaling parameter of 1/f, basically multiplying it by a constant), `B_p` (the scaling parameter of the Gaussian), `f0_p` (the value of frequency where the peak of the Gaussian will take place), and `alpSigma_p` (the width or sigma of the Gaussian). 

- With the parameters above, we can create our non-linear relationship between amplitude and frequency in the frequency domain- but we need to add some variability into these estimates, else every trial and every channel will produce the same information in the time domain. So we can then specify `chan_rel_SD ` and `trial_rel_SD`- these represent the relative standard deviation for the parameters, so we can think of them as a percentage of effect on channels (rows) and trials (segments) respectively.

- The next part of code is creating a data structure that parallels EEG data structures used in FieldTrip- by taking the time to replicate this we take the advantage of not only being organized but it also allows FieldTrip functions to be compatible with our data- which will make our life easier! Thus we create a structure called 'data' and populate it with the following fields:
- `label`: This is an empty **cell array** that will contain the names of EEG channels
- `trial`: This is an empty **cell array** that will contain matrices representing changes in amplitude (voltage) with time. There will be several cell arrays, each representing EEG data for a single trial.
- `time`: This is the time vector of our EEG dat
- `fsample`: This is a scalar that represents the sampling rate (number of data points within a second)
- `sampleinfo`: This is a matrix that represents the latencies (point in times) where a trial starts and ends

- The for loop that generates the EEG data basically creates a signal for each channel (chanii) and trial (trialii) combination. It does this by creating the non-linear function that represents amplitude, which it does some from predetermined parameters that were allowed to vary a little. These parameters generate several sine waves of different amplitudes and frequencies, which then get summed to generate one complex sine wave- this sine wave is what the signal becomes for that channel and trial combination. After that the for loop continues until all signals are generated and then saved into `data.trial`.

```
% Reset the working environment
clear all
close all

%%%%%
%%%%%%%% Part 1: Specifying Parameters to Create rsEEG Signal
%%%%%

% Set up parameters for the signal (trial)
chanNum = 32; % Number of channels
len = 2; % Seconds
smpfrq = 500; % sampling rate in Hz
trialNum = 100; % Number of trials
N = len * smpfrq; % Total samples within a trial

% Calculate the max number of sine waves
freq_res = 1/len; % Frequency resolution
fmax = smpfrq/2; % Nyquist frequency
wave_num = fmax / freq_res; % Max number of sine waves

% Amplitude-specific parameters
alpha_p = 0.5;
A_p = 0.2;
B_p = 0.1;
f0_p = 10;
alpSigma_p = 1;

% Specify the variability for channel parameters (relative SD)
chan_rel_SD = 0.10; % 10% for channels
trial_rel_SD = 0.10; % 10% for trials 

% Create channel-specific parameter scaling (outside trial loop)
rel_matrixSD = 1 + chan_rel_SD * randn(5, chanNum); % Fixed for all trials

%%%%%
%%%%%%%% Part 2: Generating the Signal
%%%%%

data = struct();
data.label = cell(chanNum, 1);
data.trial = cell(1, trialNum);
data.time = cell(1, trialNum);
data.fsample = smpfrq;
data.sampleinfo = zeros(trialNum, 2);

% Generate time vector
samp = 0:(len * smpfrq - 1);
time = samp / smpfrq;
data.time = repmat({time}, 1, trialNum);

% Add channel labels
data.label = {'Fp1', 'Fp2', 'F3', 'F4', 'C3', 'C4', 'P3', 'P4', ...
              'O1', 'O2', 'F7', 'F8', 'T7', 'T8', 'P7', 'P8', ...
              'Fz', 'Cz', 'Pz', 'Oz', 'FC1', 'FC2', 'CP1', 'CP2', ...
              'FC5', 'FC6', 'CP5', 'CP6', 'F9', 'F10', 'P9', 'P10'};

% *** MAIN GENERATION LOOP ***
currentSample = 1;
for trialii = 1:trialNum 
    % Trial-specific amplitude scaling (mild)
    trial_scale = 1 + trial_rel_SD * randn(1); % Scalar, e.g., 1 ± 0.01
    
    current_trial = zeros(chanNum, N);
    
    for chanii = 1:chanNum
        % Channel-specific parameters (consistent across trials)
        alpha = alpha_p * rel_matrixSD(1, chanii);
        A = A_p * rel_matrixSD(2, chanii);
        B = B_p * rel_matrixSD(3, chanii);
        f0 = f0_p * rel_matrixSD(4, chanii);
        alpSigma = alpSigma_p * rel_matrixSD(5, chanii);
        
        % Generate frequency components
        frq = freq_res * (1:wave_num);
        ampInv = A ./ frq.^alpha;
        alphaPeak = B * exp(-((frq - f0).^2) / (2 * alpSigma));
        amp = (ampInv + alphaPeak) * trial_scale; % Apply trial-specific scaling
        
        phases = 2 * pi * rand(1, wave_num);
        
        % Vectorized sine wave generation (faster)
        sine_wav = amp' .* sin(2 * pi * frq' * time + phases');
        current_trial(chanii, :) = sum(sine_wav, 1);
    end
    
    data.trial{trialii} = current_trial;
    data.sampleinfo(trialii, :) = [currentSample, currentSample + N - 1];
    currentSample = currentSample + N;
end
```

# Part 2: Visualizing Time-Domain Information of Simulated EEG

- Here we see the benefit of saving the simulated EEG data in a structure that is compatible with FieldTripe. Because of this we are able to use `ft_databrowser()` to visually **segments** of the EEG data. Notice that segments and trials are not the same thing- trials are fixed but segments represent how much of the EEG data we want to see in the GUI at one time. To run `ft_databrowser()`, we need to create a configuration file and fill it with some important information such as:
- `cfg.continuous`: 

```
% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928'

% Starts FieldTrip
ft_defaults

% Create a new dataset and remove fields that cause issues with `ft_databrowser()`
data2 = data;
data2 = rmfield(data2, 'fft');
data2 = rmfield(data2, 'freq');
data2 = rmfield(data2, 'complxNum');
data2 = rmfield(data2, 'mag');

% View the rsEEG data with `ft_databrowser()`
cfg = [];
cfg.continuous    = 'yes'; % Combines the trials when viewing them
cfg.channel       = 'all';
cfg.layout        = 'easycapM1.mat';
cfg.viewmode      = 'vertical';
cfg.blocksize     = 10; % time window to browse
cfg.artifactalpha = 0.8;  % this make the colors less transparent and thus more vibrant
cfg.artfctdef.blinks.artifact     = [];
cfg.artfctdef.badchannel.artifact = [];
cfg.artfctdef.muscle.artifact     = [];

% View the EEG data
artif = ft_databrowser(cfg, data2);
```

- Below can visualize some random EEG segments where we can see that the simulated EEG data looks pretty realistic (kinda). We can also see in some areas were specific trials have more voltage variance than others- which is mimicking trial by trial variability. The only minor complaint is that in real EEG data it would look a but more dirty and changes would be more gradual and affect several but typically not all channels within a recording like it does here. 

| Segment 12 | Segment 17 | Segment 18 |
|------------|------------|------------|
| <img width="656" height="490" alt="Screenshot 2025-10-21 at 11 34 02 PM" src="https://github.com/user-attachments/assets/1a0b699e-4185-47d0-991e-e23ed740ae62" /> | <img width="656" height="490" alt="Screenshot 2025-10-21 at 11 34 22 PM" src="https://github.com/user-attachments/assets/28b78b97-0aef-469f-a265-799706c2149a" /> | <img width="656" height="490" alt="Screenshot 2025-10-21 at 11 34 51 PM" src="https://github.com/user-attachments/assets/c3fbc9db-e1ea-4b5a-b29b-97d83dbd443a" /> |
