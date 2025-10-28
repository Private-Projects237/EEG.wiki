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

We are also using `ft_plottopoprep()` to generate the 'topo_dat' object structure using one line of code rather than several like we did in the previous guide. 

# Part 1: Setting Up Configurations for Data Visualization

- Below we are setting the configurations for five plotting functions. These are:
- `ft_databrowser()`
- `ft_plotchannelavg()`
- `ft_plotchannelfft()`
- `ft_plottopo()`
- `ft_plotsummarystats()`

By configuring them in the very beginning, we can just use these functions on data down below without causing clutter. Additionally we have standardized the plots so that comparing across different datasets becomes possible. 

```
% Here we will be testing the functions that we are generation
clear all;
close all;

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions

% Starts FieldTrip
ft_defaults

% Set configuration for viewing EEG data with `ft_databrowser()`
cfg_view = [];
cfg_view.continuous = 'yes'; % Combine trials
cfg_view.channel = 'all';  
cfg_view.layout = 'EEG1005.lay'; %'easycapM1.mat';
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
cfg_time.returnchanavg = 'yes';        % Returns average amplitude for each channel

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
cfg_fft.returnfft = 'yes';             % Will return amplitudes (freq) for each trial
cfg_fft.returnfftchanavg = 'yes';      % Will return averaged amplites (freq) by channel + FB!

% Set configuration for ft_plottopo()
cfg_topo = [];
cfg_topo.layout = 'EEG1005.lay';
cfg_topo.colorbar = 'no';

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
% Set seed (Produced no outlisers)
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

% Comprehensively View the clean EEG data
figure; ft_databrowser(cfg_view, data); 
data = ft_plotchannelavg(cfg_time, data);
data = ft_plotchannelfft(cfg_fft, data);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data); 

% Create the topography comprehensive plot
[topo_dat, data] = ft_plottopoprep(data);
ft_plottopo(cfg_topo, topo_dat);
```

- Below we have plots showcasing the clean rsEEG data. Interestingly, it took a while to generate this exact dataset because the majority of seeds produced EEG data that either had at least one channel as an outlier or a few trials as outliers. This may be due to how the data were programmed to introduce variation across channels and trials. 

- Anyway, we see that the continuous data appears to be normal and clean with no indication of artifacts. The single trial graphs in the time and frequency domain also appear to be good. For the time graph we see that some channels produce slightly larger amplitudes than others but it hard to tell just from the graphs alone. We see that the data are **centered**, such that the mean brain activity across channels is 0. In the frequency domain, we see that there is some variability but it is small across trials (grey lining). We also see that while there is minor variability across channels, they all have an alpha peak around 10 Hz.

- For the topography map we see random EEG activity- it appears that some areas are producing more negative activity than others in the time domain, however we know this is all random activity from the simulation. In the frequency domain we see that everything is about the same white to light red color- this shows that there is very little variability occurring in the frequency domain, which is a good thing. This will function as a good template- so as noise gets introduced into upcoming datasets, we can compare how this information gets affected.  

- The summary statistics of both the time and frequency domain look pretty good! We have no outliers present (red circles), the distribution of means and variances look to be equally distributed which is great! It is hard to see in these graphs but basically the means of the channels and trials are 0- it does **not** actually range from -4 to 4 microvolts, there is a significant notation expressing this but it overlaps with the title of the plots. When looking at the variance, we have z-scores and MAD values. The latter essentially function as z-scores, but they are more robust! They work best when the data are not normally distributed which is going to make it vital for detecting outlier when detecting noise!


| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 43 17 PM" src="https://github.com/user-attachments/assets/fa4766ad-78c0-4237-a14f-f15adf3eea97" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 2 57 39 PM" src="https://github.com/user-attachments/assets/109f3419-db65-46e9-b4d2-26fd5cc9712d" /> |

| Topography Map |
|----------------| 
| <img width="1329" height="563" alt="Screenshot 2025-10-28 at 9 58 20 AM" src="https://github.com/user-attachments/assets/8b957cd7-27e9-4f00-8f74-e19f9f7892b9" /> |

| Summary Statistics |
|--------------------|
| <img width="1017" height="388" alt="Screenshot 2025-10-24 at 1 29 14 PM" src="https://github.com/user-attachments/assets/d266fce3-4c69-4a53-9744-87467a2cbf09" /> |



# Part 3: Introducing Eye Blinks

- Eye blinks are a very common EEG artifact. As the name suggests, they are the byproduct of the participant blinking during the EEG recordings. These happen mostly during eyes-open EEG recordings since we can't expect the participant to have their eyes open during the whole recording (~ 3-5 minutes). There are cases where some experiments give participants a blinking time window where that EEG activity gets fully thrown out but that is not common in rsEEG research- mostly done during Oddball paradigms. 

```
% Set Configuration for eye blinks
cfg = struct();
cfg.blinks.channels     = [1, 2];  % Channel indices (e.g., [1, 2] for Fp1, Fp2)
cfg.blinks.amplitude    = 300;  % Peak amplitude (default: 100)
cfg.blinks.duration     = 0.1;  % Width of each blink (default: 0.3)
cfg.blinks.shape        = 2; % t-distribution degrees of freedom (default: 2)
cfg.blinks.proportion   = 0.85;  % Proportion of recording affected 

% Add blinks into the EEG data
data_blinks = ft_addblinks(cfg, data);

% Comprehensively View the Blinks EEG data
figure; ft_databrowser(cfg_view, data_blinks); 
data_blinks = ft_plotchannelavg(cfg_time, data_blinks);
data_blinks = ft_plotchannelfft(cfg_fft, data_blinks);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_blinks); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_blinks); 

% Create the topography comprehensive plot
[topo_dat, data_blinks] = ft_plottopoprep(data_blinks);
ft_plottopo(cfg_topo, topo_dat);
```

- Here we simulated eye blinks in the top two channels. In real EEG we would see this artifact more common in several frontal channels with attenuating amplitudes the farther away the electrode is from the frontal region. We see that the artifacts look like very brief spikes in activity.

- Since these artifacts were introduced into the first two electrodes, the other channels remain clean. When looking at the activity across tiles for the time and frequency domain, we see that blinks do influence the data quality for Fp1 and Fp2. In the time domain we can see the blink activity (non-overlapping) is present throughout the whole recording and that it has a clear affect on the amplitude, with the range going from maybe -60 up to 300. In the frequency domain, we see that the amplitude has also increased- the max y-value for Fp1 and Fp2 is now 25 while for the other electrodes it caps at 8 or 10. Additionally we see much more variability (grey lines) in the lower frequencies (1-15 Hz) for these channels. Since the alpha peak was fixed to cap around 6 Hz, we see that now the increase in activity from the lower frequencies masks the peak of alpha. This does not mean that it disappeared, it is still there at the same magnitude (I think) but it is hard to see because of the change in the scaling. 


- We can really see the effect that the eye blinks introduce into the both the time and frequency domain in the topographical map. Again, this information we already know from the previous plots- they are all saying the same thing. What is interesting here is that the effect is present in the delta, theta, and alpha frequency band! From the other graphs we would have thought it mostly affected delta but not the damage is pretty widespread!

- In the summary tables we see some interesting results. Starting with the time summary statistics (left table), we see that the channel amplitude means are no longer zero for the first 2 channels (Fp1, Fp2) and that many of the trials now have a mean amplitude of ~ 0.55 instead of 0. What is going on here? Well the information from the blinks is essentially pulling the mean from 0 to a more positive value, which is being capture here. In the channel plots we see that it only affects Fp1 and Fp2, which is to be expected since that is where the noise was introduced. In the trials we see that many trials were affected and that is because we added a lot of blinks into the data, so every trial with a blink had their mean shifted from 0 up to ~ 055. In terms of variability, since the blinks are happening in Fp1 and Fp2- it had the strongest effect on the variability of those channels. Thus we can see that z-scores and MAD detected them as outliers. The variances of the trials did not remain affected by this. In the frequency domain we see that blink artifacts had a much stronger effect on the activity from the channels. This mainly comes from the values in MAD, where here these values are 45 when in the time domain they were around 14. 

- **Summary**: We see that eye blinks are detrimental to the channels that they affect. They seem not not have much of an affect to overall trials activity, probably because it affects 2 out of 32 channels and they are sporadic instead of a consistent noise. They do heavily influence the power spectra, especially for the lower frequencies so this needs to be addressed to get accurate results for frontal electrodes. 


| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 44 26 PM" src="https://github.com/user-attachments/assets/7c6fe429-5e63-4ebe-9786-90b3d011359f" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 04 12 PM" src="https://github.com/user-attachments/assets/346df76d-9a68-416f-847a-48cde34bcea6" /> |


| Topography Map |
|----------------| 
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 31 22 PM" src="https://github.com/user-attachments/assets/7e504086-3a76-46b2-bfe1-5f5468642cf6" /> |

| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 03 39 AM" src="https://github.com/user-attachments/assets/e5ae6a73-b82a-4d16-8a2c-fb88494d07e3" /> |


# Part 4: Introducing Eye Horizontal Movements

- Horizontal eye movements are not as common but they can be if the participant is not wanted in advanced to not do them. This is an artifact that is caused by participants moving their eyes- this can occur while their eyes are open or closed. They essentially look like an increase or decrease (depending on which way they look) in activity that **plateaus**, with this plateau representing the duration that they keep their eyes looking in that direction. 

```
% Configure saccade parameters
cfg = struct();
cfg.sacc.channels   = [1, 2];   % Fp1, Fp2
cfg.sacc.amplitude  = 300;        
cfg.sacc.duration   = 2.5;      % Seconds
cfg.sacc.slope      = 0.2;      % Slight upward slant (0.1)
cfg.sacc.proportion = 0.40;     

% Add saccades to EEG data
data_saccades = ft_addsaccades(cfg, data);

% Comprehensively View the Saccades EEG data
figure; ft_databrowser(cfg_view, data_saccades); 
data_saccades = ft_plotchannelavg(cfg_time, data_saccades);
data_saccades = ft_plotchannelfft(cfg_fft, data_saccades);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_saccades); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_saccades); 

% Create the topography comprehensive plot
[topo_dat, data_saccades] = ft_plottopoprep(data_saccades);
ft_plottopo(cfg_topo, topo_dat);
```

- For this simulation we had the first two electrodes be influenced by horizontal artifacts, however in real EEG data it can affect several channels similar to the eye blinks. This noise is characterized by an increase in activity that remains for a second or two- indicated by the plateau. 

- Again since these artifacts were implemented into the first two channels (Fp1, Fp2), we see that those were the only channels that produced abnormal activity in both the time and frequency domain. For the time domain, we see that amplitudes have now increase to around 600 while activity from other electrodes tend to cap at 100. This is also represented in the frequency domain, where the amplitude is much larger! This is because unlike blinks, the increase in activity is sustained, which when calculating an average drastically pulls the mean away from 0! Thus the magnitude in the frequency domain is 100 when in the other channels it caps at 8 or 10- so very problematic!

- Our summary statistics are nicely able to capture the noise in the data. We see that for both time and frequency domains that the Fp1 and Fp2 channels were flagged to be noisy. We also see that their impact was drastic enough to cause trials to produce much larger variances compared to the norm. The means (which have not been programed to highlight outliers), also show that Fp1 and Fp2 have an average activity of 35 in the recording while very other channel is around 0. 

- **Summary**: Horizontal eye movements are much more detrimental to the EEG data than regular eye blinks. They both affect activity in the time and frequency domain. They are almost more likely to cause noise in trials overall than in eye blinks. 


| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 45 57 PM" src="https://github.com/user-attachments/assets/3e6518a3-b87a-4ada-b2fe-5f3e40679a53" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 05 02 PM" src="https://github.com/user-attachments/assets/e6361ea7-6ade-40b2-8cf6-5a1e19a95f00" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 32 15 PM" src="https://github.com/user-attachments/assets/13ddf0e5-4116-4560-8298-87db8a1d0ba7" /> |

| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 05 21 AM" src="https://github.com/user-attachments/assets/4d9e8154-dd08-4474-b778-e689d2853f14" /> |


# Part 5: Introducing Noisy Channels

- In the continuous data we can see that there are 3 channels that are problematic (F8, P8, CP1). They all represent different kinds of channel related artifacts. The first is called an electrode pop, this occurs when an electrode is no longer making good contact with the scalp and is unable to read in accurate data. A flatlined electrode is likely due to damage and it would have to be replaced- so it is a hardware related issue. The third artifact is also a by product of poor contact with the scalp but it could also represent line noise too. 

```
% Configure noise parameters
cfg = struct();
cfg.chan.channels      = [12, 16, 23];          
cfg.chan.noisetype     = {'pop', 'flat', 'noisy'};
cfg.chan.noisemode     = 'full';              % Full noise
cfg.chan.pop_amplitude = 1500;                  % Large pops
cfg.chan.pop_freqrange = [0.1 0.5];           % Low frequencies
cfg.chan.flat_factor   = 0.01;                % Near-flat signal
cfg.chan.noisy_amplitude = 10;                 % High-frequency noise
cfg.chan.noisy_freqrange = [40 100];          % High-frequency range

% Add channel noise to EEG data
data_channoise = ft_addchannoise(cfg, data);

% Comprehensively View the Channel Noise EEG data
%figure; ft_databrowser(cfg_view, data_channoise); 
data_channoise = ft_plotchannelavg(cfg_time, data_channoise);
data_channoise = ft_plotchannelfft(cfg_fft, data_channoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_channoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_channoise); 

% Create the topography comprehensive plot
[topo_dat, data_channoise] = ft_plottopoprep(data_channoise);
ft_plottopo(cfg_topo, topo_dat);
```

- Looking at the continuous data we can clearly see two of the EEG noisy channels (F8, and CP1). If not careful we could miss the flat lined channel (F8) but it is clearly there- it just does not pop out as much as the other two noisy channels. Here we can clearly see the characteristics of the three. The electrode pop produces amplitudes that well exceed where it should be- causing it to cross over into other electrode positions. The flatline is pretty self-explanatory. The third channel we see higher amplitudes for higher frequencies. 

- Unsurprisingly since we are messing with an entire channel we would see this effect in both the time and frequency domain. In the time domain, we can see how large the amplitudes of the trials get for F8 and CP1. Additionally for P8 we can see how small the range in the y-axis is, but it would be hard to notice if not carefully examining the y-axes across the whole figure. In the frequency domain- we can see F8 and CP1 are definitely different from the rest. For P8 we see again what sets it apart is the range of the y-axis. 

- For the summary statistics we can see that both the time and frequency domains are saying the same thing. Essentially we know that the issues are the channels (so far in all of our artifacts the channels are the direct cause of noisy EEG data), and we can see that relying on **MAD** helped us flagged exactly the channels that are problematic! Notice how well it was able to capture them compared to z-scores, which only captured one of them. The reason why is that the large amplitude generated by F8 is taking all the credit for how 'messy' or 'noisy' the EEG data is- thus the electrodes F8 and P8 are not being captured. With MAD, it is able to ignore the influence of F8 to also identify other channels that differ too much from the mean or in this case the **mean of the variance**. 

- **Summary**: Noisy channels will unsurprisingly cause major issues with the time and frequency domain data. However the damage is fully isolated to those channels- thus if they are not being used for analysis or being used as an aggregate then it really does not matter. 

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 46 49 PM" src="https://github.com/user-attachments/assets/e675015f-6329-46d9-9167-03eadf46b581" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 05 45 PM" src="https://github.com/user-attachments/assets/014162c4-3975-4c81-8eb6-05fb257a1455" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 33 12 PM" src="https://github.com/user-attachments/assets/547e7b68-3f00-4fbe-a223-6bc95e0a8913" /> |


| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 06 30 AM" src="https://github.com/user-attachments/assets/0ecb3366-0fa2-49c9-9d69-eb1d3f6281b1" /> |



# Part 6: Introducing Partially Noisy Channels

- This is a less severe version of the noisy channel information mentioned in part 5. Really we can consider this more as trial related artifacts- however these artifacts are predominantly related to factors that are influencing specific channels, just at sparse time points (trials). 

```
% Configure partial channel noise parameters
cfg = struct();
cfg.chan.channels      = [8, 16, 22];          
cfg.chan.noisetype     = {'pop', 'flat', 'noisy'};
cfg.chan.noisemode     = 'partial';            % Partial noise
cfg.chan.noiseduration = 10;                   % 10-second noise segments
cfg.chan.pop_amplitude = 1500;                  % Large pops
cfg.chan.pop_freqrange = [0.1 0.5];            % Low frequencies
cfg.chan.flat_factor   = 0.01;                 % Near-flat signal
cfg.chan.noisy_amplitude = 10;                 % High-frequency noise
cfg.chan.noisy_freqrange = [40 100];           % High-frequency range
cfg.chan.proportion     = 0.4;                 % Affect 40% of trials

% Add partial channel noise to EEG data
data_partchannoise = ft_addchannoise(cfg, data);

% Comprehensively View the Partial Channel Noise EEG data
%figure; ft_databrowser(cfg_view, data_partchannoise); 
data_partchannoise = ft_plotchannelavg(cfg_time, data_partchannoise);
data_partchannoise = ft_plotchannelfft(cfg_fft, data_partchannoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_partchannoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_partchannoise);

% Create the topography comprehensive plot
[topo_dat, data_partchannoise] = ft_plottopoprep(data_partchannoise);
ft_plottopo(cfg_topo, topo_dat);
```


- In the continuous data we can see two types of channel related artifacts occurring within the same segment but at different times (not overlapping). These are the same types of channel artifacts discussed in **part 5**. 

- 

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 48 28 PM" src="https://github.com/user-attachments/assets/45bf3b3c-6403-466a-b5c4-b09c6ceb67f5" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 06 53 PM" src="https://github.com/user-attachments/assets/fb11840e-4d31-4292-a19e-200d17b1bf64" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 39 38 PM" src="https://github.com/user-attachments/assets/23add3f4-144a-4b83-b20c-bf0e211b5f78" /> |

| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 07 29 AM" src="https://github.com/user-attachments/assets/9a170f4d-c246-4b11-baa9-a241dd86f665" /> |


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
%figure; ft_databrowser(cfg_view, data_muscle); 
data_muscle = ft_plotchannelavg(cfg_time, data_muscle);
data_muscle = ft_plotchannelfft(cfg_fft, data_muscle);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_muscle); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_muscle);

% Create the topography comprehensive plot
[topo_dat, data_muscle] = ft_plottopoprep(data_muscle);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 49 43 PM" src="https://github.com/user-attachments/assets/d81d1088-7f39-400d-ab1f-0d1d239eab88" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 08 29 PM" src="https://github.com/user-attachments/assets/65da6f86-836c-4b40-873a-6b64c5d43093" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 41 05 PM" src="https://github.com/user-attachments/assets/6147fc3b-76d5-4482-a2f6-5beeed133628" /> |

| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 08 42 AM" src="https://github.com/user-attachments/assets/7798ab70-1d0d-4afb-98ea-21c0c7727c37" /> |


# Part 8: Introducing Line Noise

```
% Create a configuration file to add line noise
cfg = struct();
cfg.linenoise.freq       = 50;
cfg.linenoise.amplitude  = 8;
cfg.linenoise.harmonics  = [100 150];

% Add linenoise into the data
data_linenoise = ft_addlinenoise(cfg, data);

% Comprehensively View Linenoise in the EEG data
%figure; ft_databrowser(cfg_view, data_linenoise); 
data_linenoise = ft_plotchannelavg(cfg_time, data_linenoise);
data_linenoise = ft_plotchannelfft(cfg_fft, data_linenoise);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_linenoise); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_linenoise);

% Create the topography comprehensive plot
[topo_dat, data_linenoise] = ft_plottopoprep(data_linenoise);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 51 16 PM" src="https://github.com/user-attachments/assets/d3c4c46c-008c-44cd-be62-e82bed27899c" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 09 15 PM" src="https://github.com/user-attachments/assets/2e3066e3-ec33-4d11-ae67-ef6fda8d46a8" /> |


| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 42 15 PM" src="https://github.com/user-attachments/assets/ced61bbd-c563-4f27-a420-f75b592e8727" /> |


| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 09 32 AM" src="https://github.com/user-attachments/assets/21a77b04-3e49-4691-b8c2-4f9649a03f1f" /> |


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
%figure; ft_databrowser(cfg_view, data_sweat); 
data_sweat = ft_plotchannelavg(cfg_time, data_sweat);
data_sweat = ft_plotchannelfft(cfg_fft, data_sweat);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_sweat); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_sweat);

% Create the topography comprehensive plot
[topo_dat, data_sweat] = ft_plottopoprep(data_sweat);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 54 36 PM" src="https://github.com/user-attachments/assets/cb6412c7-fcda-4b3a-9f99-a3e5e035b4a2" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 09 59 PM" src="https://github.com/user-attachments/assets/6993cffd-fc0c-4a1f-a028-266a881cf216" /> |


| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 43 51 PM" src="https://github.com/user-attachments/assets/092df018-169d-4022-88cf-c4e814d00c2c" /> |


| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 11 10 AM" src="https://github.com/user-attachments/assets/d70b9cd9-b4c7-4382-bb2f-652aacb03ab1" /> |


# Part 10: Adding Slow Drifts


```
% Create a configuration to add a slow DC offset
cfg = struct();
cfg.drift.slope     = 100;       
cfg.drift.polarity  = 'mixed';

% Introduce slow drifts into the data
data_drift = ft_adddrift(cfg, data);

% Comprehensively View Slow Drifts in the EEG data
%figure; ft_databrowser(cfg_view, data_drift); 
data_drift = ft_plotchannelavg(cfg_time, data_drift);
data_drift = ft_plotchannelfft(cfg_fft, data_drift);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_drift); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_drift);

% Create the topography comprehensive plot
[topo_dat, data_drift] = ft_plottopoprep(data_drift);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 55 13 PM" src="https://github.com/user-attachments/assets/a105828c-aca0-4866-bda0-afadfc7d6c31" /> |

| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 10 53 PM" src="https://github.com/user-attachments/assets/492796a7-d010-4083-9495-d89bff785af9" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 44 50 PM" src="https://github.com/user-attachments/assets/4d76fedf-bfc8-454f-9ae9-65d8355e4862" /> |


| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 13 24 AM" src="https://github.com/user-attachments/assets/cfc01ef3-4966-4c10-b7ef-e7575c89a130" /> |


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
%figure; ft_databrowser(cfg_view, data_heart); 
data_heart = ft_plotchannelavg(cfg_time, data_heart);
data_heart = ft_plotchannelfft(cfg_fft, data_heart);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_heart); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_heart);

% Create the topography comprehensive plot
[topo_dat, data_heart] = ft_plottopoprep(data_heart);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing The Continuous Data |
|---------------------------------|
| <img width="786" height="573" alt="Screenshot 2025-10-28 at 2 56 05 PM" src="https://github.com/user-attachments/assets/97b2442f-0319-4661-8ec5-ce30bb8cf450" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1007" height="616" alt="Screenshot 2025-10-28 at 3 11 41 PM" src="https://github.com/user-attachments/assets/efd23bcc-6060-4a19-a019-6e7a58aa4a4f" /> |

| Topography Map |
|----------------|
| <img width="1324" height="586" alt="Screenshot 2025-10-28 at 3 45 42 PM" src="https://github.com/user-attachments/assets/74f147d0-a32f-49c4-a0ec-76989c9be2f6" /> |

| Summary Statistics |
|--------------------|
| <img width="1015" height="385" alt="Screenshot 2025-10-24 at 3 23 26 AM" src="https://github.com/user-attachments/assets/09ce4e28-59ad-4ffd-a68c-ac8a07a4e150" /> |