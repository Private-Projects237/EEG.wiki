# Overview
This wiki page will be describing the cleaning steps to a simulated rsEEG dataset with several types of noise introduce into it. There will be a high emphasis on visualizing the data in this page. The idea is that if our cleaning techniques are doing a good job, then we should be able to confirm this by looking at the data. Since EEG data can get quite long- plots have been generated to simplify the cleaning process- thus there are more ways to inspect the EEG data than just viewing the whole thing serially using the `ft_databrowser()` function.

# Part 1: Simulating the rsEEG data

- Below we have code to simulate rsEEG data. This time we are using the function `ft_rseegsimulation2()`. This function introduces a few more parameters which influences how correlated channels are to each other. We did this to make the simulated data more realistic. Additionally we use the `ft_visualization()` function, which basically calls forth several configuration structures that can be used the following custom visualization functions:
- `ft_databrowser`
- `ft_plotchannelavg()`
- `ft_plotchannelfft()`
- `ft_plottopo()`
- `ft_plotsummarystats()`
- `ft_plotstack()`
- `ft_plotchantrialfft()`


```
% Here we will be testing the functions that we are generation
clear all;
close all;

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions
addpath 'C:\Users\lledesma\Documents\MATLAB\NoiseTools' % To run NoiseTools toolbox functions

addpath(genpath('C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun') ); % To run ALL custom FieldTrip functions

% Starts FieldTrip
ft_defaults

%%%%%%%%%%%%%%%% SET UP DATA VISUALIZATION CONFIGURATION %%%%%%%%%%%%%%%%%%

% Load in cfg structures for visualization
[cfg_view, cfg_time, cfg_fft, cfg_topo, cfg_sum, cfg_stack, cfg_chntrfft] = ft_visualizationcfgs();


%%%%%%%%%%%%%%%%%%%%%%%%% SIMULATING EEG DATA %%%%%%%%%%%%%%%%%%%%%%%%%%%%%

% Create a structure to simulate channel correlated EEG data
cfg = struct();
cfg.nchan = 32;           % Number of channels (Required)
cfg.triallength = 2;      % Trial length in seconds (Required)
cfg.fsample = 500;        % Sampling frequency (Required)
cfg.ntrials = 100;        % Number of trials (Required)
cfg.alpha = 0.5;          % 1/f^alpha, rate of decay
cfg.noisescale = 8;       % Scaling factor for 1/f noise (default = 0.2)
cfg.peakamp = 4;          % Scaling factor for alpha peak (Gaussian)
cfg.peakfreq = 10;        % Center frequency of alpha peak (Hz)
cfg.chanvar = 0.14;       % Variability across channels
cfg.trialvar = 0.04;      % Variability across trials

cfg.globalweight = 0.87;  
cfg.localamp = 2.5;
cfg.sensornoise = 0.4;

% Add channel labels
cfg.label = {'Fp1','Fp2','F7','F3','Fz','F4','F8','F9','F10','FC5','FC1',...
             'FC2','FC6','T7','C3','Cz','C4','T8','CP5','CP1','CP2','CP6',...
             'P7','P3','Pz','P4','P8','P9','P10','O1','Oz','O2'}';

% Generate the EEG data
rng(157); data = ft_rseegsimulation2(cfg);

% View the data
figure; ft_databrowser(cfg_view, data);
```

| Quick Data Visualization |
|--------------------------|
| <img width="651" height="456" alt="Screenshot 2025-11-12 at 6 41 12 PM" src="https://github.com/user-attachments/assets/c573dc83-7ca2-4e41-bb7f-7d25d2c4ce07" /> |

# Part 2: Introducing Noise

- Below we use several custom functions to add noise into the EEG data. The noise artifacts included were blinks, noisy electrodes, muscle artifacts, sweat artifacts (I tried), noisy channels within trials, heart artifacts, slow drift. 

```
%%%%%%%%%%%% INTRODUCE NOISE INTO THE EEG DATASET %%%%%%%%%%%%%%%

% Create a configuration to add eye blinks into the data
cfg = struct();
cfg.blinks.channels     = [1, 2];  % Channel indices (e.g., [1, 2] for Fp1, Fp2)
cfg.blinks.amplitude    = 350;  % Peak amplitude (default: 100)
cfg.blinks.duration     = 0.1;  % Width of each blink (default: 0.3)
cfg.blinks.shape        = 2; % t-distribution degrees of freedom (default: 2)
cfg.blinks.proportion   = 0.40;  % Proportion of recording affected 

% Add blinks into the EEG data
rng(157); data_blinks = ft_addblinks(cfg, data);

% Create a configuration to an electrode pop and flat channel
cfg = struct();
cfg.chan.channels      = [13, 14, 20];          
cfg.chan.noisetype     = {'pop', 'noisy', 'flat'};
cfg.chan.noisemode     = 'full';              % Full noise
cfg.chan.pop_amplitude = 1700;                  % Large pops
cfg.chan.pop_freqrange = [0.1 0.5];           % Low frequencies
cfg.chan.flat_factor   = 0.01;                % Near-flat signal
cfg.chan.noisy_amplitude = 65;                 % High-frequency noise
cfg.chan.noisy_freqrange = [40 100];          % High-frequency range
cfg.chan.attenuated_factor = 0.01;

% Add channel noise to EEG data
rng(157); data_channoise = ft_addchannoise(cfg, data_blinks);

% Create a configuration to add muscle artifacts (delete these segmente)
cfg = struct();
cfg.muscle.channels   = [1:12, 17:19, 21:28];
cfg.muscle.freqrange  = [30 100];      % Frequency band for muscle noise (Hz)
cfg.muscle.duration   = [0.8 3.0];    % Short, strong clench
cfg.muscle.amplitude  = 180;
cfg.muscle.proportion =  0.1;
cfg.muscle.nbursts    = [2 3];

% Add muscle artifacts into the EEG data
rng(157); data_muscle = ft_addmuscle(cfg, data_channoise);

% Create a configuration to add muscle artifacts again (interpolate these)
cfg = struct();
cfg.muscle.channels   = [8:11];
cfg.muscle.freqrange  = [30 100];      % Frequency band for muscle noise (Hz)
cfg.muscle.duration   = [0.8 3.0];    % Short, strong clench
cfg.muscle.amplitude  = 220;
cfg.muscle.proportion =  0.1;
cfg.muscle.nbursts    = [2 3];

% Add muscle artifacts into the EEG data
rng(157); data_muscle2 = ft_addmuscle(cfg, data_muscle);

% Configure partial channel noise parameters
cfg = struct();
cfg.chan.channels      = [3, 8, 12, 16, 22, 28];          
cfg.chan.noisetype     = {'pop', 'pop', 'flat', 'flat', 'noisy', 'noisy'};
cfg.chan.noisemode     = 'partial';            % Partial noise
cfg.chan.noiseduration = 5;                   % 10-second noise segments
cfg.chan.pop_amplitude = 1500;                  % Large pops
cfg.chan.pop_freqrange = [0.1 0.5];            % Low frequencies
cfg.chan.flat_factor   = 0.01;                 % Near-flat signal
cfg.chan.noisy_amplitude = 15;                 % High-frequency noise
cfg.chan.noisy_freqrange = [40 100];           % High-frequency range
cfg.chan.proportion     = 0.2;                 % Affect 40% of trials

% Add partial channel noise to EEG data
rng(157); data_partchannoise = ft_addchannoise(cfg, data_muscle2);

% Create a configuration to add sweat noise
cfg = struct();
cfg.sweat.duration   = [1 3.5];
cfg.sweat.amplitude  = 900;
cfg.sweat.proportion = 0.02;
cfg.sweat.coverage   = 0.9;
cfg.sweat.smoothness = 0.99;
cfg.sweat.npeaks     = [1 2];

% Add sweat artifacts into the data
rng(157); data_sweat = ft_addsweat(cfg, data_partchannoise);

% Create a configuration for heart beat artifacts
cfg = struct();
cfg.heartbeat.channels  = [29:32];  
cfg.heartbeat.rate      = 70;
cfg.heartbeat.amplitude = 135;

% Add heart artifacts into the data
rng(157); data_heart = ft_addheartbeat(cfg, data_sweat);

% Create a configuration to add a slow DC offset
cfg = struct();
cfg.drift.slope        = 25;       
cfg.drift.polarity     = 'mixed';
cfg.drift.slope_var    = 50;
cfg.drift.k            = 0.3; % Lower value more skew

% Introduce slow drifts into the data
rng(157); data_noisy = ft_adddrift(cfg, data_heart);

% Quick stack plot
cfg_stack.trial = 7; ft_plotstack(cfg_stack, data_noisy);
```

| Visualizing the Data (One Trial) |
|----------------------------------|
| <img width="599" height="396" alt="Screenshot 2025-11-12 at 6 45 31 PM" src="https://github.com/user-attachments/assets/8195d386-a00b-4ea0-9988-33fcb8e8f64f" /> |


# Part 3: Functions Before Cleaning Begins

- Here we introduce some information before we start the cleaning process. We start by introducing the `.elec` field into the data, which will provide electrode positions that functions like `ft_channelrepair()` will need. Additionally we will also need the neighbour structure, so that we know what the neighboring channels to each electrode is. Lastly, we need to use `ft_inittracker()` to create the cfg structure within data that will track preprocessing outputs. 

```
% Add electrode positions into the data (10-05 template)
elec_file = which('standard_1005.elc');
data_noisy.elec = ft_read_sens(elec_file);

% Define neighbors using the standard 10-05 template
cfg = [];
cfg.method    = 'distance';        % or 'triangulation'
cfg.layout    = 'EEG1005.lay';     % Your layout file
neighbours    = ft_prepare_neighbours(cfg);

% Generate the configuration structure
data_noisy = ft_inittracker(data_noisy);
```

# Part 4: Detrending the data

```


```
