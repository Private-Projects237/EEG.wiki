# Overview
This guide will be generating common EEG artifacts by using custom made functions. These functions are applied directly onto simulated EEG data using the `ft_rseegsimulation()`. For more information on this function, please visit: [Generating and Visualizing Resting‐state EEG Data (Part 2)](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Resting%E2%80%90state-EEG-Data-(Part-2)). To generate artifacts we will be using:
- `ft_addblinks()`: Adds eye blinks
- `ft_addsaccades()`: Adds horizontal eye movements
- `ft_addchannoise()`: Adds different types of channel noise
- `ft_addmuscle()`: Adds muscle artifacts
- `ft_addlinenoise()`: Introduces line noise into all channels
- `ft_addsweat()`: Adds sweat artifacts
- `ft_adddrift()`: Adds a DC offset 
- `ft_addheartbeat()`: Adds heart beat noise

# Part 1: Setting Up Configurations for Data Visualization

- Below we are setting the configurations for four plotting functions. These are:
- `ft_databrowser()`
- `ft_plotchannelavg()`
- `ft_plotchannelfft()`
- `ft_plotsummarystats()`

By configuring them in the very beginning, we can just use these functions on data down below without causing clutter. Additionally we have standardized the plots so that comparing across different datasets becomes possible. 

```
% Here we will be testing the functions that we are generation
clear all
close all

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions

% Starts FieldTrip
ft_defaults

% Set configuration for viewing EEG data with `ft_databrowser()`
cfg_view = [];
cfg_view.continuous = 'yes'; % Combine trials
cfg_view.channel = 'all';  
cfg_view.layout = 'easycapM1.mat';
cfg_view.viewmode = 'vertical';
cfg_view.blocksize = 5; % seconds
cfg_view.ylim = [-60, 60]; % Set y-axis limits 
cfg_view.artifactalpha = 0.8;
cfg_view.position = [100, 100, 1200, 800];  % [left, bottom, width, height] in pixels

% Create a configuration to plot the EEG time data by channel `ft_plotchannelavg()`
cfg_time = struct();
cfg_time.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg_time.layout = [8, 4];              % Grid dimensions [rows, columns]
cfg_time.figsize = [650, 800];        % Figure size [width, height] in pixels
cfg_time.plotindividual = 'yes';       % Plot individual trials ('yes', 'no')
cfg_time.plotmean = 'yes';             % Plot mean across trials ('yes', 'no')
cfg_time.titlefontsize = 14;           % Font size for main title
cfg_time.chantitlefontsize = 10;       % Font size for channel titles
cfg_time.labelfontsize = 12;           % Font size for axis labels
cfg_time.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]

% Create a configuration to plot the EEG frequency data by channel `ft_plotchannelfft()`
cfg_fft = struct();
cfg_fft.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg_fft.layout = [8, 4];              % Grid dimensions [rows, columns]
cfg_fft.figsize = [650, 800];        % Figure size [width, height] in pixels
cfg_fft.plotindividual = 'yes';       % Plot individual trials ('yes', 'no')
cfg_fft.plotmean = 'yes';             % Plot mean across trials ('yes', 'no')
cfg_fft.titlefontsize = 14;           % Font size for main title
cfg_fft.chantitlefontsize = 10;       % Font size for channel titles
cfg_fft.labelfontsize = 12;           % Font size for axis labels
cfg_fft.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]
cfg_fft.freqrange = [1, 40];          % Frequency range for x-axis [min, max] in Hz

% Create the configuration to plot summary statistics `ft_plotsummarystats()`
cfg_sum = struct();
cfg_sum.outlier_sd = 3;               % SD threshold for outlier detection
cfg_sum.layout = [2, 5];              % Grid dimensions [rows, columns]
cfg_sum.figsize = [650, 500];        % Figure size [width, height] in pixels
cfg_sum.outermargin = [0.02, 0.02, 0.96, 0.96]; % Outer margins [left, bottom, width, height]
cfg_sum.channel = 'all';              % Channels to plot ('all' or cell array of labels)
cfg_sum.datatype = 'time';            % Data type ('time' for data.trial, 'freq' for data.fft)
```

# Part 2: Simulating and Visualizing Clean Resting-State EEG (rsEEG) Data

- Please review the link at the beginning of the guide for a refresher on `ft_rseegsimulation()`. 

```
% Create a configurations structure to simulate clean EEG data
cfg = struct();
cfg.nchan = 32;           % Number of channels (Required)
cfg.triallength = 2;      % Trial length in seconds (Required)
cfg.fsample = 500;        % Sampling frequency (Required)
cfg.ntrials = 100;        % Number of trials (Required)
cfg.alpha = 0.5;          % 1/f^alpha, rate of decay
cfg.noisescale = 8;     % Scaling factor for 1/f noise (default = 0.2)
cfg.peakamp = 4;        % Scaling factor for alpha peak (Gaussian)
cfg.peakfreq = 10;        % Center frequency of alpha peak (Hz)
cfg.peaksigma = 1.5;        % Sigma for alpha peak (Gaussian)
cfg.chanvar = 0.15;       % Variability across channels
cfg.trialvar = 0.15;      % Variability across trials

% Add channel labels
cfg.label = {'Fp1', 'Fp2', 'F3', 'F4', 'C3', 'C4', 'P3', 'P4', ...
            'O1', 'O2', 'F7', 'F8', 'T7', 'T8', 'P7', 'P8', ...
            'Fz', 'Cz', 'Pz', 'Oz', 'FC1', 'FC2', 'CP1', 'CP2', ...
            'FC5', 'FC6', 'CP5', 'CP6', 'F9', 'F10', 'P9', 'P10'};

% Simulate the EEG data
data = ft_rseegsimulation(cfg);

% Comprehensively View the clean EEG data
figure; ft_databrowser(cfg_view, data); 
ft_plotchannelavg(cfg_time, data);
data = ft_plotchannelfft(cfg_fft, data);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data); 
data = rmfield(data, 'fft');
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="862" height="557" alt="Screenshot 2025-10-23 at 9 21 09 PM" src="https://github.com/user-attachments/assets/8a8f9514-6d3f-436c-a14f-dd47735e9713" />|


| Time and Frequency Properties |
|-------------------------------|
| <img width="998" height="612" alt="Screenshot 2025-10-23 at 9 08 42 PM" src="https://github.com/user-attachments/assets/1ee703d7-b846-4377-92ee-1a202855e162" /> |

| Summary Statistics |
|--------------------|
| <img width="1019" height="390" alt="Screenshot 2025-10-23 at 9 05 55 PM" src="https://github.com/user-attachments/assets/4d373006-de9f-45a7-ae61-c47d862ec0ff" /> |
