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
cfg_fft.freqrange = [1, 60];          % Frequency range for x-axis [min, max] in Hz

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
% Set seed (Produced no outliers)
rng(157); % 157!!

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
cfg.chanvar = 0.08;       % Variability across channels
cfg.trialvar = 0.08;      % Variability across trials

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
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |


# Part 3: Introducing Eye Blinks


```
% Set Configuration for eye blinks
cfg_blinks = struct();
cfg_blinks.channels     = [1, 2];  % Channel indices (e.g., [1, 2] for Fp1, Fp2)
cfg_blinks.amplitude    = 300;  % Peak amplitude (default: 100)
cfg_blinks.duration     = 0.1;  % Width of each blink (default: 0.3)
cfg_blinks.shape        = 2; % t-distribution degrees of freedom (default: 2)
cfg_blinks.proportion   = 0.85;  % Proportion of recording affected 

% Add blinks into the EEG data
data_blinks = ft_addblinks(cfg_blinks, data);

% Comprehensively View the Blinks EEG data
figure; ft_databrowser(cfg_view, data_blinks); 
ft_plotchannelavg(cfg_time, data_blinks);
data_blinks = ft_plotchannelfft(cfg_fft, data_blinks);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_blinks); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_blinks); 
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |


# Part 4: Introducing Eye Horizontal Movements

```
% Configure saccade parameters
cfg_sacc = struct();
cfg_sacc.channels   = [1, 2];   % Fp1, Fp2
cfg_sacc.amplitude  = 300;        
cfg_sacc.duration   = 2.5;      % Seconds
cfg_sacc.slope      = 0.2;      % Slight upward slant (0.1)
cfg_sacc.proportion = 0.40;     

% Add saccades to EEG data
data_saccades = ft_addsaccades(cfg_sacc, data);

% Comprehensively View the Saccades EEG data
figure; ft_databrowser(cfg_view, data_saccades); 
ft_plotchannelavg(cfg_time, data_saccades);
data_saccades = ft_plotchannelfft(cfg_fft, data_saccades);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_saccades); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_saccades); 

```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |



# Part 5: Introducing Noisy Channels


```
% Configure noise parameters
cfg_noise = struct();
cfg_noise.channels      = [12, 16, 23];          
cfg_noise.noisetype     = {'pop', 'flat', 'noisy'};
cfg_noise.noisemode     = 'full';              % Full noise
cfg_noise.pop_amplitude = 1500;                  % Large pops
cfg_noise.pop_freqrange = [0.1 0.5];           % Low frequencies
cfg_noise.flat_factor   = 0.01;                % Near-flat signal
cfg_noise.noisy_amplitude = 10;                 % High-frequency noise
cfg_noise.noisy_freqrange = [40 100];          % High-frequency range

% Add channel noise to EEG data
data_channoise = ft_addchannoise(cfg_noise, data);

% Comprehensively View the Channel Noise EEG data
figure; ft_databrowser(cfg_view, data_channoise); 
ft_plotchannelavg(cfg_time, data_channoise);
data_channoise = ft_plotchannelfft(cfg_fft, data_channoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_channoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_channoise); 
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |



# Part 6: Introducing Partially Noisy Channels


```
% Configure partial channel noise parameters
cfg_partnoise = struct();
cfg_partnoise.channels      = [8, 16, 22];          
cfg_partnoise.noisetype     = {'pop', 'flat', 'noisy'};
cfg_partnoise.noisemode     = 'partial';            % Partial noise
cfg_partnoise.noiseduration = 10;                   % 10-second noise segments
cfg_partnoise.pop_amplitude = 1500;                  % Large pops
cfg_partnoise.pop_freqrange = [0.1 0.5];            % Low frequencies
cfg_partnoise.flat_factor   = 0.01;                 % Near-flat signal
cfg_partnoise.noisy_amplitude = 10;                 % High-frequency noise
cfg_partnoise.noisy_freqrange = [40 100];           % High-frequency range
cfg_partnoise.proportion     = 0.4;                 % Affect 40% of trials

% Add partial channel noise to EEG data
data_partchannoise = ft_addchannoise(cfg_partnoise, data);

% Comprehensively View the Partial Channel Noise EEG data
figure; ft_databrowser(cfg_view, data_partchannoise); 
ft_plotchannelavg(cfg_time, data_partchannoise);
data_partchannoise = ft_plotchannelfft(cfg_fft, data_partchannoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_partchannoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_partchannoise);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |



# Part 7: Introducing Muscle Artifacts


```
% Create a configuration to add muscle artifacts
cfg = struct();
cfg.muscle.channels   = [1:12];          % Fp1, Fp2, F7, F3, etc.
cfg.muscle.freqrange  = [30 100];      % Frequency band for muscle noise (Hz)
cfg.muscle.duration   = [0.8 2.0];    % Short, strong clench
cfg.muscle.amplitude  = 120;
cfg.muscle.nbursts    = [2 4];

% Add muscle artifacts into the EEG data
data_muscle = ft_addmuscle(cfg, data);

% Comprehensively View the Muscle EEG data
figure; ft_databrowser(cfg_view, data_muscle); 
ft_plotchannelavg(cfg_time, data_muscle);
data_muscle = ft_plotchannelfft(cfg_fft, data_muscle);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_muscle); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_muscle);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |




# Part 8: Introducing Line Noise

```
% Create a configuration file to add line noise
cfg = struct();
cfg.linenoise.freq       = 50;
cfg.linenoise.amplitude  = 8;
cfg.linenoise.harmonics  = [100 150];

% Add line noise into the data
data_linenoise = ft_addlinenoise(cfg, data);

% Comprehensively View Line Noise in the EEG data
figure; ft_databrowser(cfg_view, data_linenoise); 
ft_plotchannelavg(cfg_time, data_linenoise);
data_linenoise = ft_plotchannelfft(cfg_fft, data_linenoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_linenoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_linenoise);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |



# Part 9: Introducing Sweat Artifacts


```
% Create a configuration to add sweat noise
cfg = struct();
cfg.sweat.duration   = [3 5];
cfg.sweat.amplitude  = 400;
cfg.sweat.proportion = 0.3;
cfg.sweat.coverage   = 0.9;
cfg.sweat.smoothness = 0.85;
cfg.sweat.npeaks     = [2 3];

% Add sweat artifacts into the data
data_sweat = ft_addsweat(cfg, data);

% Comprehensively View Sweat Artifacts in the EEG data
figure; ft_databrowser(cfg_view, data_sweat); 
ft_plotchannelavg(cfg_time, data_sweat);
data_sweat = ft_plotchannelfft(cfg_fft, data_sweat);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_sweat); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_sweat);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |





# Part 10: Adding Slow Drifts


```
% Create a configuration to add a slow DC offset
cfg = struct();
cfg.drift.slope     = 100;       
cfg.drift.polarity  = 'mixed';

% Introduce slow drifts into the data
data_drift = ft_adddrift(cfg, data);

% Comprehensively View Slow Drifts in the EEG data
figure; ft_databrowser(cfg_view, data_drift); 
ft_plotchannelavg(cfg_time, data_drift);
data_drift = ft_plotchannelfft(cfg_fft, data_drift);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_drift); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_drift);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |


# Part 11: Adding Heart Beats


```
% Create a configuration for heart beat artifacts
cfg = struct();
cfg.heartbeat.channels  = [1:5, 23:28];  % Fp1, Fp2, F7, F8, T7, T8
cfg.heartbeat.rate      = 50;
cfg.heartbeat.amplitude = 200;

% Add heart artifacts into the data
data_heart = ft_addheartbeat(cfg, data);

% Comprehensively View Slow Drifts in the EEG data
figure; ft_databrowser(cfg_view, data_heart); 
ft_plotchannelavg(cfg_time, data_heart);
data_heart = ft_plotchannelfft(cfg_fft, data_heart);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_heart); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_heart);
```

| Visualizing The Continuous Data |
|---------------------------------|
|  |


| Time and Frequency Properties |
|-------------------------------|
| |

| Summary Statistics |
|--------------------|
|  |