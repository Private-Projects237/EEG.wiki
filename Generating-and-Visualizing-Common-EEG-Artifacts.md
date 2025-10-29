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
cfg.label = {'Fp1','Fp2','F7','F3','Fz','F4','F8','F9','F10','FC5','FC1',...
             'FC2','FC6','T7','C3','Cz','C4','T8','CP5','CP1','CP2','CP6',...
             'P7','P3','Pz','P4','P8','P9','P10','O1','Oz','O2'}';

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

- Below we have plots showcasing the **clean rsEEG data**. Interestingly, it took a while to generate this exact dataset because the majority of seeds produced EEG data that either had at least one channel as an outlier or a few trials as outliers. This may be due to how the data were programmed to introduce variation across channels and trials. 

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

- Eye blinks are a very common EEG artifact. As the name suggests, they are the byproduct of the participant blinking during the EEG recordings. These happen mostly during eyes-open EEG recordings since we can't expect the participant to have their eyes open during the whole recording (~ 3-5 minutes). There are cases where some experiments give participants a blinking time window where that EEG activity gets fully thrown out but that is not common in rsEEG research- mostly done during oddball paradigms. 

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

- Here we simulated eye blinks in the top two channels. In real EEG we would see this artifact more common in several frontal channels with attenuating amplitudes the farther away the electrodes are from the frontal region. We see that the artifacts look like very brief spikes (peaks) in activity.

- Since these artifacts were introduced into the first two electrodes, the other channels remain clean. When looking at the activity in the time and frequency domain, we see that blinks do influence the data quality for Fp1 and Fp2. In the time domain, we can see the blink activity (non-overlapping) is present throughout the whole recording and that it has a clear affect on the amplitude, with the range going from maybe -60 up to 300. In the frequency domain, we see that the amplitude has also increased- the max y-value for Fp1 and Fp2 is now 25 while for the other electrodes it caps at 8 or 10. Additionally we see much more variability (grey lines) in the lower frequencies (1-15 Hz) for these channels. Since the alpha peak was fixed to cap around 6 Hz, we see that now the increase in activity from the lower frequencies masks the peak of alpha. This does not mean that it disappeared, it is still there at the same magnitude (I think) but it is hard to see because of the change in the scaling. 

- We can really see the effect that the eye blinks introduce into the both the time and frequency domain in the topographical map. Again, this information we already know from the previous plots- they are all saying the same thing. What is interesting here is that the effect is present in the delta, theta, and alpha frequency bands! From the other graphs we would have thought it mostly affected delta but here we see the damage is pretty widespread!

- In the summary tables we see some interesting results. Starting with the time summary statistics (left table), we see that the channel amplitude means are no longer zero for the first 2 channels (Fp1, Fp2) and that many of the trials now have a mean amplitude of ~ 0.55 instead of 0. They also have red circles around them indicating that they are outliers. What is going on here? Well the added blinks are essentially pulling the mean away from 0 to a more positive value, which is being capture here. In the channel plots we see that it only affects Fp1 and Fp2, which is to be expected since that is where the noise was introduced. In the trials we see that **many trials** were affected. This is in consequence of the several blinks that were added throughout the data- so a lot of trials were affected in the process. In terms of variability, since the blinks are happening in Fp1 and Fp2- it had the strongest effect on the variability of those channels. Thus we can see that z-scores and MAD scores detected them as outliers. The variances of the trials did not remain affected by this. In the frequency domain we see that blink artifacts had a much stronger effect on the activity from the channels. This mainly comes from the values in MAD, where here these values are 45 when in the time domain they were around 14. 

- **Artifact Effect**: We see that eye blinks are detrimental to the channels that they affect. The biggest issue is that they increase the mean of the amplitude for the channels affected, which is present single-trial time and frequency plots and in the topography map. Thus if we were to analyze electrodes with blinks, they will have a larger mean than the remaining channels just because of noise- biasing our results.

- **Artifact Detection**: Our channel means and variances using both z-scores and MAD are really good at capturing the affected channels. This is we have real EEG data with blink artifacts our code should be able to flag them! 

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
| <img width="1023" height="387" alt="Screenshot 2025-10-28 at 3 59 09 PM" src="https://github.com/user-attachments/assets/357033f0-285d-4ad3-bc9f-d422df569cfd" /> |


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
- For this simulation we had the first two electrodes be influenced by horizontal artifacts, however in real EEG data it can affect several channels similar to the eye blinks. This noise is characterized by a strong increase or decrease in activity that is sustained for a second or two- indicated by the plateau. 

- Again since these artifacts were implemented into the first two channels (Fp1, Fp2), we see that those were the only channels that produced abnormal activity in both the time and frequency domain. For the time domain, we see that there are trials where the amplitudes spike up to positive or negative 200 for the affected electrodes. This is also represented in the frequency domain, where the amplitude is much larger! This is because unlike blinks, the increase in activity is sustained, which when calculating an average drastically pulls the mean away from 0! Thus the magnitude in the frequency domain is 100 when in the other channels it caps at 8 or 10- so very problematic!

- The topographical map also show the effects of the blinks on the data. They are most obvious in the delta and theta frequency domain plots- where there is a surge in activity in the frontal electrodes. The time domain also looks distorted, with a strong negative polarity in the frontal channels.  

- Our summary statistics at first glance look odd but they corroborate our findings in the time and frequency domains. The problem are the Fp1 and Fp2 channel, which is captured in the means and variance plots. The means are shown to be negative or much smaller than the average of 0, which is what our topographical map showed. Several trials are marked as outliers but that is expected from having consistent noise embedded within a couple of channels, 

- **Artifact Effect**: We see that horizontal eye movements are very detrimental to the channels that they affect. Like blinks- they increase the amplitude of the time domain- however the polarity difference masks how damaging it really is. We can truly see the damage in the frequency domain, where the amplitude magnitude is around 10x stronger than the other channels. 

- **Artifact Detection**: Fortunately, we can easily capture this type of noise with the channel mean and variances outlier detection. This makes sense since the more dramatic the original data is corrupted from noise, the easier it is to detect since it begins to look more and more different from the norm (unaffected channels). 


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
| <img width="1018" height="387" alt="Screenshot 2025-10-28 at 4 00 22 PM" src="https://github.com/user-attachments/assets/4e53c3dd-1c60-4747-a7ee-82651ea07fc2" /> |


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

- Looking at the continuous data we can clearly see two of the EEG noisy channels (F8FC2 and P7). If not careful we could miss the flat lined channel (Cz) but it is clearly there- it just does not pop out as much as the other two noisy channels. Here we can clearly see the characteristics of the three. The electrode pop produces amplitudes that well exceed where it should be- causing it to cross over into other electrode positions. The flatline is pretty self-explanatory. The third channel we see higher amplitudes for higher frequencies. 

- Unsurprisingly since we are messing with an entire channel we would see this effect in both the time and frequency domain. In the time domain, we can see how large the amplitudes of the trials get for FC2. The P7 electrode has a thick black line, which represents the mean- we see that the mean is more like a set of values rather than one, and that is due to constant going up and down quickly characteristic. Additionally for Cz we can see how small the range in the y-axis is, but it would be hard to notice if not carefully examining the y-axes across the whole figure. In the frequency domain- we can see Fc2 and P7 are definitely different from the rest. For C we see again what sets it apart is the range of the y-axis, but due to scaling it is not super obvious to notice. 

- The topography map shows a common feature that represents noisy channel. This is represented by a small spot where there is a lot of activity taking place there. In our data this represents the FC2 channel, since it's magnitude is dominating the other channels. We can see that this dominance is taking place in all frequency bands as well! 

- The summary statistics has a lot of information but essentially we see that it was able to capture the three artifact channels in the frequency domain using both the means and the variances (MAD). Notice here z-scores become less reliable to identify noise due to how **non-normally distributed** the means and variances are. Again trials are expected to be flagged as artifacts due to the noise- interestingly there were a lot fewer trials flagged as artifacts than I would have anticipated. 

- **Artifact Effect**: Noisy channels are detrimental to the amplitudes of the time and frequency domain. We see the biggest problem is the affected channels- specifically from an electrode pop will drastically change the mean, which will represent very large isolated activity compared to other channels- very bad for statistical analysis. 

- **Artifact Detection**: The information from the frequency domain- both the mean and MAD variance was able to capture the noisy channels- which is great!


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
| <img width="1018" height="387" alt="Screenshot 2025-10-28 at 4 01 21 PM" src="https://github.com/user-attachments/assets/34aeda89-fb6c-4fa7-9dc8-c5d2855ab179" /> |


# Part 6: Introducing Partially Noisy Channels

- This is a less severe version of the noisy channel information mentioned in part 5. Really we can consider this more as trial related artifacts- however these artifacts are predominantly related to factors that are influencing specific channels, just at sparse time points (trials). We simulated this data since a lot of time we expected channels to be noisy for a duration of the EEG recording and then either correct themselves after sometime or maybe they were corrected by a researcher during the recording. 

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

- In the continuous data we can see all tree types of channel related artifacts occurring within the same segment but at different times (semi overlapping). These are the same types of channel artifacts discussed in **part 5**. We see a signature electrode pop in F9, some flatlining in Cz and some high energy in high frequencies in CP6. 

- The time and frequency domain plots were also able to capture these artifacts- we can see some single trials with large amplitudes in F9 and a slightly larger black like in CP6. It is more easier to tell in the frequency domain- especially for Cz since we can see some grey lines that represent weird frequency information for some of the trials. 

- The topography map in this dataset is weird, we see that there is concentrated higher activity in the top left region, which is where electrode F9 is located. Again it's the electrode pop artifact that is dominating the other channels. 

- Here we see that our summary statistics were able to capture all three partially noisy electrodes in our data. However, this was only possible using the channel means in the frequency domain, which is not necessarily a good thing. What we really want is to capture noise using the variances- however they only captured F9 and CP6, not the 'flatlined' electrode Cz. Fortunately, this may not necessarily be a bad thing when inspecting more closely the frequency domain. For Cz, it is true we do see trials that produced weird information in this domain, however, when looking at the black line, which is the average, honestly it does not look to be that different from the other channels. Therefore we can argue that even though noise is present, it is not that detrimental to the signal!

- **Artifact Effect**: Noisy channels even when partially affected are still detrimental to the signal. We can see this in the time and frequency domain. The electrode pop artifact is by far the worst one. It also seems that sometimes having a flatlined electrode (at least how we programmed one, which could be completely wrong), is not that problematic when calculating an aggregate (do not use for single trial analysis). 

- **Artifact Detection**: The information from the frequency domain- both the mean and MAD variance were able to capture the more hard core noisy channel artifacts such as sparse electrode pops and increase activity in higher frequencies. 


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
| <img width="1018" height="381" alt="Screenshot 2025-10-28 at 4 02 31 PM" src="https://github.com/user-attachments/assets/8f676f73-70fe-4807-9539-563a1e150690" /> |


# Part 7: Introducing Muscle Artifacts

- Muscle artifacts are very common type of noise seen in EEG data and they are usually due to facial movements made by the participant. Technically, blink artifacts are a type of muscle artifact, since they capture the muscles moving when the eyes are blinking or shifting in gaze. We refer to them as blinks just because of convenience and since they represent a very distinct type of noise in the data. General muscle artifacts look like very high activity in higher frequencies occurring in several electrodes that are close together for a second or two at a time. The most common muscle movement is the clenching of the jaw, which introduces a lot of noise into the signal- this is what we simulated below. 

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

- The continuous data shows the muscle artifacts that are present in 12 channels, however this type of noise is not present throughout the whole signal, just at specific segments. This type of artifact is now going to be different from the previous ones discussed since it is affecting several channels in our data, around ~38 %. This can potentially produce problems since our artifact detection plots sorta depends on having several channels being cleaned. If on the other hand we have a dataset with a large number of bad channels then the channels identified as outlier will technically be the **good channels**!

- The noise is much easier to visualize in the frequency domain than in the time domain, but the characteristics are still present in both regardless. In the time domain we see that amplitudes have jumped to between - 200 and 200 while other non affected channels at most are between -100 and 100. In the frequency domain we see the largest magnitude in frequencies between 20 and 40, which makes sense since this is essentially muscle artifacts aka large activity in higher frequencies of the signal. 

- The topography looks quite odd! We can clearly see something is wrong based on what the time map is showing us, that there is a lot of negative activity occurring in the frontal region. By far the most help part of this graph is the beta plot, where we can see a lot of activity in the frontal electrodes and very little every where else- this is consistent with the characteristics of muscle artifacts. 

- The summary statistics now are showing a bunch of mess everywhere- basically red circles are everywhere. The plot that is best describing what is occurring in our data really is the variance in the frequency domain (MAD). We essentially see a clustering, where the frontal electrodes (the first 12 channels) produce very large variances- that are all similar to each other- while the remaining electrodes produce variances closer to 0 (MAD). This makes sense since this is essentially what we programmed as noise- in the time domain what complements this is the means of the channels. 

- **Artifact Effect**: Muscle artifacts are detrimental to the signal, especially since they influence many channels instead of a few. Like other artifacts we cover, they shift the means of the amplitudes, which will bias our results when we analyze them. They also can ruin several trials, however in the real world this probably would not be likely unless a participant is sabotaging or was failed to be told by the researcher to not clench their jaw- this artifact being present throughout the whole recording would be very unlikely. 
 
- **Artifact Detection**: In this simulated data we were able to capture the problem using the channel variance information (MAD) in the frequency domain. In real EEG data, we will probably just use information from the trials, such as the variance in the time domain to identify and remove/reject these bad segments. If somehow they are very common in the signal- then maybe ICA would be able to help (isolate the component for us to reject it from the signal). 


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
| <img width="1018" height="381" alt="Screenshot 2025-10-28 at 4 04 38 PM" src="https://github.com/user-attachments/assets/7a189cfb-b959-4a2a-8c08-683aa96cd8aa" /> |


# Part 8: Introducing Line Noise

- Line noise is a very common artifact in EEG research. It is caused by power lines and being in the vicinity of some electrical source. It is essentially characterized as an extremely large amplitude within a very narrow frequency window of 50 or 60 Hz, depending on the country (50 Hz in Europe and 60 Hz in the US). As of right now, it is not entirely clearly to me how this influences the signal- and based on the results it does not seem to do much. However, it is probably because I am missing something- a big problem from this type of artifact is that it contaminates the `fft()` process due to **spectral leakage**- meaning that our spectral results essentially can become inaccurate in capturing our data.  However, using like the Welch method could potentially by-pass all of this- food for thought. 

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

- The only noticeable differences here in the plots is just that in the frequency domain we can see that spike in activity at 50 Hz. Nothing else seems to be different.  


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

- Sweat artifacts have to be the worst most annoying types of artifacts that can occur to your data. We can think of the as horizontal eye blinks but that occur to **almost all your channels**. Essentially the damage being created by this is simply just egregious. The cause is usually sweat on the participant's head which prevents the EEG from sometime getting good data. The only good thing from this type of data is that it is usually transient (last a second or two) and most likely will be very easy to finding by looking at trials- a potential problem is that the plots my flag clean channels as artifacts- so that is something we will need to ignore. 

```
% Create a configuration to add sweat noise
cfg = struct();
cfg.sweat.duration   = [1 3.5];
cfg.sweat.amplitude  = 900;
cfg.sweat.proportion = 0.3;
cfg.sweat.coverage   = 0.9;
cfg.sweat.smoothness = 0.99;
cfg.sweat.npeaks     = [1 2];

% Add sweat artifacts into the data
data_sweat = ft_addsweat(cfg, data);

% Comprehensively View Sweat Artifacts in the EEG data
figure; ft_databrowser(cfg_view, data_sweat); 
data_sweat = ft_plotchannelavg(cfg_time, data_sweat);
data_sweat = ft_plotchannelfft(cfg_fft, data_sweat);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, data_sweat); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, data_sweat);

% Create the topography comprehensive plot
[topo_dat, data_sweat] = ft_plottopoprep(data_sweat);
ft_plottopo(cfg_topo, topo_dat);
```

- Looking at the continuous data, based on what we know from our previous artifacts, we can see that this type of noise is absolutely disgusting. We see that more than 90% of channels are affected and that the noise is an increase or decrease in amplitude that is almost like a hybrid of eye blinks and saccades with the amplitude increased to the max. We see that the amplitudes however look to be affected in the same way, but in real sweat artifacts the amplitudes by channels do very with some of them being influenced more than others. 

- We can see the in both the time and frequency domain that information across trials is horrendous. There really is not much more to say the artifacts are so obvious.

- The topography map shows the same noisy features as we say with noisy channels, where we saw that an electrode pop would produce a small isolated area of large activity. But in this case, these dots represent the few electrodes that are **clean**- this is because the majority of channels are bad- so the few clean channels are being perceived as outliers- because they are outliers for being clean in a sense.

- For the summary plots we have to be very careful when interpreting the results. By far the biggest indicator of not interpreting them at face value is the information from the channel means in the frequency domain- we see that only **3 channels** have a mean of 0 while the rest have mean of either positive or negative ~ 170. This shows that in reality, most of the channels are bad and that the outleir variances we are seeing should be ignored- the only way to solve this problem is to somehow remove the influence of the low frequencies- possibly by a high-pass filter or using a polynomial regression or basically deleting the contaminated trials. 

- **Artifact Effect**: From all the artifacts we covered this one leads to essentially unusable data since it has a very strong effect on almost all of the channels. 
 
- **Artifact Detection**: Our current approach will identify the clean channels as outliers- so for this type or artifact we will need to add some contingencies to fail to capture this. This is the first artifact covered where our current system does not work well. 


| Visualizing The Continuous Data |
|---------------------------------|
| <img width="775" height="570" alt="Screenshot 2025-10-28 at 6 33 21 PM" src="https://github.com/user-attachments/assets/567deee7-6649-4d6c-82f6-0637fb34e765" /> |


| Time and Frequency Properties |
|-------------------------------|
| <img width="1010" height="610" alt="Screenshot 2025-10-28 at 6 34 36 PM" src="https://github.com/user-attachments/assets/0fffd212-e9d9-42b0-ba59-bb6ece6feb86" /> |


| Topography Map |
|----------------|
| <img width="1329" height="572" alt="Screenshot 2025-10-28 at 6 35 11 PM" src="https://github.com/user-attachments/assets/9235c14a-1d8a-4701-b06d-0077945b7519" /> |


| Summary Statistics |
|--------------------|
| <img width="1017" height="383" alt="Screenshot 2025-10-28 at 6 36 17 PM" src="https://github.com/user-attachments/assets/4d76b72b-a5db-4dea-bb38-f2c6d435410d" /> |



# Part 10: Adding Slow Drifts

- To explain slow drifts, let's first think of our data which is essentially the y-axis increasing and decreasing in an oscillating pattern over time. So far we have visualized these lines as horizontals- going from left to right in a more or less straight line if we ignore of the oscillations. However, there are cases where this is not what happens, and instead the lines are trending either up or downwards- this is essentially called a slow drift and also needs to be taken care of. 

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

- Here we see in the continuous data how the slow drift works, where channels are essentially moving in a diagonal non horizontal trend. 

- We can see that this completely messes with the time domain, since signals become either very large or very small- depending on which way the slope is trending. In the frequency domain, it produces larger amplitudes specifically for the lower frequencies and this is affecting all of the channels.

- The information in the topographical maps also support our observations of the frequency domain- where we see a darker red for delta across the whole scalp- representing the increase in the magnitude there. 

- Our summary statistics easily capture the main feature of this type of artifact and we can see that in the means of the trial in the time domain. So what is going on? Why is there a diagonal line? Well essentially the amplitude of each segment is slightly decreasing with time. In the channels we see that some channels are increasing and some are decreasing, but most of them are decreasing- thus the general trend for trials is this decrease (**ecological fallacy**), which the trial mean plot captures. 

- **Artifact Effect**: The biggest problem with this type of artifact is that it increases the amplitude in the frequency domain of the lower frequencies- for example the red coloring of the delta plot in the topographical map. This will bias our results if we want to analyze EEG data at this frequency band. 
 
- **Artifact Detection**: The plot showing the trend in increasing means can capture this artifact but relying on the variance in terms of red circles does not! For this type of artifact some slope would have to be generated from the data and maybe a t-test would indicate its presence or not. This also assumes that this slow drift is fixed, which may not be the case. 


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
| <img width="1018" height="381" alt="Screenshot 2025-10-28 at 4 07 36 PM" src="https://github.com/user-attachments/assets/d6e0328f-5671-4176-81e8-91d4fd3e8798" /> |


# Part 11: Adding Heart Beats

- Heart beats are also artifacts that can surprisingly influence the EEG data. They are extremely easy to confirm if the participant also has their EKG measured at the same time as their EEG- so you would see small peaks in the EEG data that fully overlap with the peaks of the EKG. If this is not measure we can still see them as small regular peaks, similar to small blinks but that follow a consistent rhythm as a heart does. 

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

- In the visual data we can see some heart artifacts- they are very short, increase the amplitude of the signal and also affects several channels.

- We can easily see this affecting both the time and frequency domain- where the regular beats are essentially creating these heart pulse ERPs. visually they look pretty cool but obviously this is not brain activity and we don't want it in our signal. Additionally, we can see how this type artifact causes **spectral leakage**- meaning that the energy from a specified frequency, like the one we used to generate the heart artifacts, **leaks** and distorts activity in nearby frequencies. We can easily see that here with the large greyness in the lower frequencies for the affected channels. 

- Because the heart beats are an increase in amplitude and the polarity always goes one direction (if it goes up it will always go up in the recording and vice versa), we will see this pull the mean in the time domain- we see this to be the case where we see red activity in frontal and parietal electrodes where the heart artifacts are present. Additionally we can see this noise actually have an affect in **all frequencies**!

- The summary plots capture something interesting but not that surprising- we see that only channels are being marked as problematic and not trials. Why is this the case? Well the amplitudes of the heart activity visually look small and are also very transient (super brief)- this means that an individual trial barely gets affected by this noise, since its not large- however within channels this small affects is additive, which makes them pop as outliers. 

- **Artifact Effect**: This type of artifact is similar to blinks in that it pulls the mean of the channels away from 0, which would bias our results if we want to analyze it. Additionally, it causes severe **spectral leakage** in the frequency domain, which makes it very problematic to do analysis across frequency bands. 
 
- **Artifact Detection**: Our plots do detect the channels as problematic which is good! However, it would be better to find a way to remove this noise without interpolating all of these channels, with maybe the exception if we only interpolated these channels in small segments. 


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
| <img width="1018" height="381" alt="Screenshot 2025-10-28 at 4 08 27 PM" src="https://github.com/user-attachments/assets/748ac418-2072-4032-bc19-05ed01bd776d" /> |

