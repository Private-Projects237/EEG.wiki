# Overview

This wiki is the first introduction to generate EEG data and visualizing it using custom made functions that follow the FieldTrip framework. The goal is to specify configuration structures that contain information about different parameters that will be used by these custom functions. For information on their specifics, check: [Custom FieldTrip Functions](https://github.com/Private-Projects237/EEG/tree/main/FieldTripFun).

Here we will be using the following five functions:
- `ft_rseegsimulation()`: To generate clean resting-state EEG data
- `ft_plotchannelavg()`: To visualized single trial amplitudes for each channel
- `ft_plotchannelfft()`: To visualize single trial power spectra for each channel
- `ft_plottopo()`: To generate topography maps of the time and frequency domains
- `ft_plotsummarystats()`: To obtain standardized variance measures of channels and trials in both the time and frequency domains (separately)

# Part 1: Generating the resting-state EEG data

- Here we will be using the `ft_rseegsimulation()` function to generate relative clean resting-state EEG (rsEEG) data. This function does this by using a 1/f decay function plus a Gaussian to mimic the power spectra that we would see in rsEEG. The parameters to create this function are in the code and each one has a description next to it as a comment. 

- **Disclaimer**: This is an oversimplification to how EEG data looks like- in the future I plan on making something that would be more accurate!

```
% Here we will be testing the functions that we are generation
clear all
close all

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions

% Starts FieldTrip
ft_defaults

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
            'FC5', 'FC6', 'CP5', 'CP6', 'F9', 'F10', 'P9', 'P10'}';

% Simulate the EEG data
data = ft_rseegsimulation(cfg);
```

# Part 2: Visualizing Single Trial Amplitudes for Each Channel 

- From the generated data saved in the previous step, we input that along with a new configuration structure to create this plot using the `ft_plotchannelavg()` function. These parameters are mostly cosmetic. 

- There is one important parameter which is `cfg.returnchanavg = 'yes'`. This will return back our 'data' object with the field `avgtime`. This information will be important for the `ft_plottopo()` function. 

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
cfg.returnchanavg = 'yes';        % Return average amplitude for each channel (vector)

% Plot the time series data
data = ft_plotchannelavg(cfg, data);
```

| Single Trial Amplitude Across Time for Each Channel |
|-----------------------------------------------------|
| <img width="920" height="550" alt="Screenshot 2025-10-27 at 7 04 09 PM" src="https://github.com/user-attachments/assets/59a0e100-11df-459d-be8f-4ab40fec886c" /> |

# Part 3: Visualizing Single Trial Power Spectra for Each Channel

- This function is doing a little bit more than just plotting because it also takes the EEG data and runs `fft()` on it behind the scenes. What we see in the plot is the power spectra shown as amplitudes (not power). Also we are running this in a slightly messy way, like there are better ways to run `fft()` that how we are doing it, but for right now that does not matter much. We also specified the following parameters:
    - cfg.returnfft = 'yes';  
    - cfg.returnfftchanavg = 'yes';
- The first parameter will be important for the `ft_plotsummarystats()` function and both parameters are needed for `plottopo()`. 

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
cfg.returnfft = 'yes';            % Will return field `.fft` with spectra information
cfg.returnfftchanavg = 'yes';     % Will return several fiels with aggregate spectra information

% Plot the power spectra
data = ft_plotchannelfft(cfg, data);
```


| Single Trial Amplitude Across Frequencies for Each Channel |
|------------------------------------------------------------|
| <img width="920" height="550" alt="Screenshot 2025-10-27 at 7 04 42 PM" src="https://github.com/user-attachments/assets/27231346-7c28-4d72-953b-d6c983651d6b" /> |

# Part 4: Visualizing Topography Maps

- Here we have topography maps, which basically allow us to see how amplitudes of channels compare to the other channels in the data. For example, the heat map lets us quickly see where there is more activity occurring (aka from channel locations) or vice versa. What effects the strength of the color is essentially the magnitude of the difference- the more channels are different from each other the more we would see that as color differences (i think). 

```
% Set configuration for ft_plotTopo()
cfg_topo = [];
cfg_topo.layout = 'EEG1005.lay';
cfg_topo.colorbar = 'no';  

% Create a dataset to graph the topography (a bit tedious)
topo_dat = struct();
topo_dat.label = data.label;
topo_dat.avgtime = data.avgtime;
topo_dat.avgfft = data.avgfft;
topo_dat.avgdelta = data.avgdelta;
topo_dat.avgtheta = data.avgtheta;
topo_dat.avgalpha = data.avgalpha;
topo_dat.avgbeta= data.avgbeta;

% Create the topography comprehensive plot
ft_plottopo(cfg_topo, topo_dat);
```

| EEG Topography Maps |
|---------------------|
| <img width="1338" height="450" alt="Screenshot 2025-10-27 at 7 19 49 PM" src="https://github.com/user-attachments/assets/cab093e0-23e9-4404-87ae-efe4266ff6aa" /> |


# Part 5: Visualizing Variance of Channels and Trials in Time and Frequency Domains (Separately)

- Lastly, here we use the same function twice, the `ft_plotsummarystats()` function to generate summary statistics of the data. To get this function to work, we need to have the `.fft` field in our data object. Since it is the same function, to switch between a summary plot of the time domain to the frequency domain we need to specify that in the `cfg.datatype` field. 

- We also coded to return back **red circles** around data points that are essentially 3 SD away from the mean! This will make it easy to identify outliers as channels or trials and to get a rough sense of how many there are. Since we generated this simulated data to be clean, and chose a specific seed to generate it- these red circles are not present. 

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
| <img width="775" height="464" alt="Screenshot 2025-10-27 at 7 52 28 PM" src="https://github.com/user-attachments/assets/b9ef5a2c-78ff-46dc-97fc-1815e70f2e7a" /> |

| Summary Statistics for the Frequency Domain |
|---------------------------------------------|
| <img width="775" height="464" alt="Screenshot 2025-10-27 at 7 52 06 PM" src="https://github.com/user-attachments/assets/b7aff73d-9b86-429c-98c6-5ae885aed64d" /> |

