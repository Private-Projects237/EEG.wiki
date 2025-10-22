# Overview

This wiki is the first introduction to generate EEG data and visualizing it using custom made functions that follow the FieldTrip framework. The goal is to specify configuration structures that contain information about different parameters that will be used by these custom functions. For information on their specifics, check: [Custom FieldTrip Functions](https://github.com/Private-Projects237/EEG/tree/main/FieldTripFun).

Here we will be using the following four functions:
- `ft_rseegsimulation()`: To generate clean resting-state EEG data
- `ft_plotchannelavg()`: To visualized single trial amplitudes for each channel
- `ft_plotchannelfft()`: To visualize single trial power spectra for each channel
- `ft_plotsummarystats()`: To obtain standardized variance measures of channels and trials in both the time and frequency domains (separately)

# Part 1: Generating the resting-state EEG data

- Here we will be using the `ft_rseegsimulation()` function to generate relative clean resting-state EEG (rsEEG) data. This function does this by using a 1/f decay function plus a Gaussian to mimic the power spectra that we would see in rsEEG. The parameters to create this function are in the code and each one has a description next to it as a comment. 

```
% Here we will be testing the functions that we are generation
clear all
close all

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions

% Starts FieldTrip
ft_defaults

% Set seed
rng(123);

% Create a configurations folder
cfg = struct();
cfg.nchan = 32;           % Number of channels (Required)
cfg.triallength = 2;      % Trial length in seconds (Required)
cfg.fsample = 500;        % Sampling frequency (Required)
cfg.ntrials = 100;        % Number of trials (Required)
cfg.alpha = 0.5;          % 1/f^alpha, rate of decay
cfg.noisescale = 0.2;     % Scaling factor for 1/f noise
cfg.peakamp = 0.1;        % Scaling factor for alpha peak (Gaussian)
cfg.peakfreq = 10;        % Center frequency of alpha peak (Hz)
cfg.peaksigma = 1;        % Sigma for alpha peak (Gaussian)
cfg.chanvar = 0.10;       % Variability across channels
cfg.trialvar = 0.10;      % Variability across trials

% Add channel labels
cfg.label = {'Fp1', 'Fp2', 'F3', 'F4', 'C3', 'C4', 'P3', 'P4', ...
            'O1', 'O2', 'F7', 'F8', 'T7', 'T8', 'P7', 'P8', ...
            'Fz', 'Cz', 'Pz', 'Oz', 'FC1', 'FC2', 'CP1', 'CP2', ...
            'FC5', 'FC6', 'CP5', 'CP6', 'F9', 'F10', 'P9', 'P10'};

% Simulate the EEG data
data = ft_rseegsimulation(cfg);

```

# Part 2: Visualizing Single Trial Amplitudes for Each Channel 

- From the generated data saved in the previous step, we input that along with a new configuration structure to create this plot using the `ft_plotchannelavg()` function. These parameters are mostly cosmetic. 

```
% Create a configuration to plot the EEG time data by channel 
cfg = struct();
cfg.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg.layout = [8, 4];              % Grid dimensions [rows, columns]
cfg.figsize = [1200, 800];        % Figure size [width, height] in pixels
cfg.plotindividual = 'yes';       % Plot individual trials ('yes', 'no')
cfg.plotmean = 'yes';             % Plot mean across trials ('yes', 'no')
cfg.titlefontsize = 14;           % Font size for main title
cfg.chantitlefontsize = 10;       % Font size for channel titles
cfg.labelfontsize = 12;           % Font size for axis labels
cfg.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]

% Plot the time series data
ft_plotchannelavg(cfg, data);
```

| Single Trial Amplitude Across Time for Each Channel |
|-----------------------------------------------------|
| <img width="914" height="550" alt="Screenshot 2025-10-22 at 6 35 26 PM" src="https://github.com/user-attachments/assets/e6985150-7986-4145-80cc-65de3cc3df2e" /> |

# Part 3: Visualizing Single Trial Power Spectra for Each Channel

- This function is doing a little bit more than just plotting because it also takes the EEG data and runs `fft()` on it behind the scenes. What we see in the plot is the power spectra shown as amplitudes (not power). Additionally this function returns back the 'data' object with a `.fft` field which has amplitude information for the power spectra. This will become important for the next step. 

```
% Create a configuration to plot the EEG frequency data by channel 
cfg = struct();
cfg.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg.layout = [8, 4];              % Grid dimensions [rows, columns]
cfg.figsize = [1200, 800];        % Figure size [width, height] in pixels
cfg.plotindividual = 'yes';       % Plot individual trials ('yes', 'no')
cfg.plotmean = 'yes';             % Plot mean across trials ('yes', 'no')
cfg.titlefontsize = 14;           % Font size for main title
cfg.chantitlefontsize = 10;       % Font size for channel titles
cfg.labelfontsize = 12;           % Font size for axis labels
cfg.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]
cfg.freqrange = [1, 50];          % Frequency range for x-axis [min, max] in Hz

% Plot the power spectra
data = ft_plotchannelfft(cfg, data);
```

| Single Trial Amplitude Across Frequencies for Each Channel |
|------------------------------------------------------------|
| <img width="914" height="550" alt="Screenshot 2025-10-22 at 6 36 31 PM" src="https://github.com/user-attachments/assets/e50fd355-a034-4856-aab5-3bdafe233462" /> |



# Part 4: Visualizing Variance of Channels and Trials in Time and Frequency Domains (Separately)

- Lastly, here we use the same function twice, the `ft_plotsummarystats()` function to generate summary statistics of the data. To get this function to work, we need to have the `.fft` field in our data object. Since it is the same function, to switch between a summary plot of the time domain to the frequency domain we need to specify that in the `cfg.datatype` field. 

```
% Create the configuration to plot summary statistics of the time domain
cfg = struct();
cfg.outlier_sd = 3;               % SD threshold for outlier detection
cfg.layout = [2, 5];              % Grid dimensions [rows, columns]
cfg.figsize = [1000, 600];        % Figure size [width, height] in pixels
cfg.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]
cfg.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg.datatype = 'time';            % Data type ('time' for data.trial, 'freq' for data.fft)

% Generate summary statistics plot (time)
ft_plotsummarystats(cfg, data)

% Update configuration to include frequency info
cfg.datatype = 'freq';  

% Generate summary statistics plot (time)
ft_plotsummarystats(cfg, data)
```

| Summary Statistics for the Time Domain | 
|----------------------------------------|
| <img width="768" height="410" alt="Screenshot 2025-10-22 at 6 37 07 PM" src="https://github.com/user-attachments/assets/204bebd3-b6a5-4562-9115-69e810e7dfb6" /> |

| Summary Statistics for the Frequency Domain |
|---------------------------------------------|
| <img width="768" height="410" alt="Screenshot 2025-10-22 at 6 37 38 PM" src="https://github.com/user-attachments/assets/66cb97f1-d9b5-4e4b-8bf3-84cca5488d5d" /> |
