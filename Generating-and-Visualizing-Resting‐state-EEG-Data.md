# Overview

This guide will be showing code that will generate dummy resting-state EEG (rsEEG) data. We will be doing this by essentially generating amplitudes that will have a 1/f decay function. In addition, the vector of amplitudes that we will generate will also have a Gaussian in it to mimic alpha activity seen in the frequency domain of rsEEG. The goal in generating the rsEEG is to get a better feel for how EEG data works and this will all be done by using the FieldTrip framework. Meaning that the data structures we create and their fields will end up being compatible with FieldTrip functions and follow the same data saving format of saving data within cell arrays. For a brief review of EEG data structures and cell arrays within them visit: [Generating Dummy Data Compatible with FieldTrip](https://github.com/Private-Projects237/EEG/wiki/Generating-Dummy-Data-Compatible-with-FieldTrip)

Additionally, a major component will also be in how to **visualize** the EEG data since the EEG data itself is a matrix of a long list of numbers. Having ways to essentially summarizes information from channels and trials will be vital when deciding how much confidence we want to put into the signal representing brain activity rather than artifact.  

Below we are showing the code written out in its entirety- we see that in the initial code chunk the first lines represent information related to parameter specifications while the remaining lines use those parameters produce something- whether that be generating signals or figures. This is by design as it makes the code easier to read. Additionally, this layout also allows us to generate functions that will basically substitute all non-parameter related code lines. Thus, all of these code chunks will be saved as functions and then used in follow-up guides- however here we can familiarize ourselves with the more nitty details. 

To see us using these as functions visit: [Generating and Visualizing Resting‐state EEG Data (Part 2)](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Resting%E2%80%90state-EEG-Data-(Part-2))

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

% Creating the data structure that will hold the simulated EEG data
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
- `cfg.continuous`: Basically concatenates all of the trials into one continuous signal which makes it possible for us to specify segments longer than the trials in the GUI.
- `cfg.channel`: We specify that we want to see all channels
- `cfg.layout `: This is a default layout within FieldTrip, one of several, that basically lets the function know we have 32 electrodes whose position align with the 10/20 system or something like that.
- `cfg.viewmode`: Show that we want the channels as the y-axis
- `cfg.blocksize`: How long in seconds we want the EEG segment on the GUI to be
- `cfg.artifactalpha`: Shows some transparency to the plotted signals (cosmetic)

- We also specify some artifact fields that can allow us to manually highlight regions of the EEG data that correspond with a specific type of artifact (we will not do that here). 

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
| <img width="656" height="300" alt="Screenshot 2025-10-21 at 11 34 02 PM" src="https://github.com/user-attachments/assets/1a0b699e-4185-47d0-991e-e23ed740ae62" /> | <img width="656" height="300" alt="Screenshot 2025-10-21 at 11 34 22 PM" src="https://github.com/user-attachments/assets/28b78b97-0aef-469f-a265-799706c2149a" /> | <img width="656" height="300" alt="Screenshot 2025-10-21 at 11 34 51 PM" src="https://github.com/user-attachments/assets/c3fbc9db-e1ea-4b5a-b29b-97d83dbd443a" /> |


# Part 3: Visualizing Amplitude Activity Across Trials Within Channels

- Below we have code to visualize EEG data across all trials- this information is organized for activity within the same electrode. The idea is that it could indicate to us if activity for at least one of the trials deviates considerably compared to the others. 

```
% Create a figure with tiled layout, small spacing between plots
figure;
set(gcf, 'Position', [100, 100, 1200, 800], 'Color', 'white'); % Fixed-size figure
t = tiledlayout(8, 4, 'TileSpacing', 'compact', 'Padding', 'tight'); % 8x4 grid

% Concatenate trials into 3D matrix and compute mean across trials
data3D = cat(3, data.trial{:}); % 32x1000xtrialNum
averaged_matrix = mean(data3D, 3); % 32x1000, mean across trials

% Add a title to the entire tiled layout
title(t, 'Average Amplitude (Voltage) Activity Across Channels', 'FontSize', 14, 'FontWeight', 'bold');

% Plot average brain activity for each channel
for ch = 1:chanNum
    nexttile;
    hold on; % Allow multiple plots in the same tile
    % Plot all trials for this channel at once (faster than looping)
    plot(data.time{1}, squeeze(data3D(ch,:,:))', 'Color', [0.7 0.7 0.7], 'LineWidth', 0.5); % Grey lines
    % Plot the mean for this channel
    plot(data.time{1}, averaged_matrix(ch,:), 'Color', 'k', 'LineWidth', 2); % Black line
    hold off;
    set(gca, 'XTick', [], 'YTick', [], 'Box', 'on'); % Remove ticks, keep box
    axis tight; % Fit axes tightly
    title(['Ch ', num2str(ch)], 'FontSize', 10); % Slightly larger font
end

% Optional: Add axis labels to specific tiles for clarity
xlabel(t, 'Time (s)', 'FontSize', 12); % Label for entire layout
ylabel(t, 'Amplitude', 'FontSize', 12);

% Minimal outer margins
t.OuterPosition = [0.02 0.02 0.96 0.96]; % Very tight edges
```

- For this plot we specified that we wanted an 8 x 4 grid. This works best for this dataset that has 32 electrode. The black line represents the average brain activity for all trials within that electrode- the grey lines represents the activity for an individual trial. 

| Visualizing Amplitude Across Trials Within Channels |
|-----------------------------------------------------|
| <img width="696" height="512" alt="Screenshot 2025-10-22 at 3 29 34 AM" src="https://github.com/user-attachments/assets/07985289-2fad-488f-8f83-da9739e43ea7" /> |

# Part 4: Visualizing FFT (Amplitude) Activity Across Trials Within Channels

- For this plot we are generating the power spectra for each channel using information from all trials in the recording. 

```
% Create a vector to save average amplitude information for each channel
data.fft = cell(1, trialNum);
data.freq = cell(1, trialNum);

% For each trial
for trial = 1:trialNum

    % Compute FFT
    signal = data.trial{trial}; % Extract the current signal (matrix)
    N = length(signal); % Number of samples
    fft_chan = fft(signal, [], 2); % Run fft on all rows in the matrix
    fft_chan = fft_chan / N; % Normalized FFT
    freq_axis = (0:N-1) * smpfrq / N; % Frequency axis for FFT
    freq_axis = freq_axis(1:floor(N/2)+1); % Positive frequencies only
    fft_magnitude = abs(fft_chan(:, 1:floor(N/2)+1)); % Magnitude spectrum
    fft_amp = fft_magnitude;
    fft_amp(:,2:end-1) = 2 * fft_amp(:,2:end-1); % Account for negative frequencies

    % Save the Frequency Domain Amplitude and Frequency Vector
    data.complxNum{trial} = fft_chan;
    data.mag{trial} = fft_magnitude;
    data.fft{trial} = fft_amp;
    data.freq{trial} = freq_axis;
end

% Create a figure with tiled layout, small spacing between plots
figure;
set(gcf, 'Position', [100, 100, 1200, 800], 'Color', 'white'); % Fixed-size figure
t = tiledlayout(8, 4, 'TileSpacing', 'compact', 'Padding', 'tight'); % 8x4 grid

% Concatenate trials into 3D matrix and compute mean across trials
fft_data3D = cat(3, data.fft{:}); % 32x501xtrialNum
fft_averaged_matrix = mean(fft_data3D, 3); % 32x501, mean across trials

% Add a title to the entire tiled layout
title(t, 'Average Power Spectra Activity Across Channels', 'FontSize', 14, 'FontWeight', 'bold');

% Restrict x-axis to make visualizing the data easier
x_axis_range = [1, 50]; % 

% Plot average brain activity for each channel
for ch = 1:chanNum
    nexttile;
    hold on; % Allow multiple plots in the same tile
    % Plot all trials for this channel
    plot(data.freq{1}, squeeze(fft_data3D(ch,:,:))', 'Color', [0.7 0.7 0.7], 'LineWidth', 0.5); % Grey lines
    % Plot the mean for this channel
    plot(data.freq{1}, fft_averaged_matrix(ch,:), 'Color', 'k', 'LineWidth', 2); % Black line
    hold off;
    % Set axis properties (apply XLim after axis tight)
    set(gca, 'XTick', [], 'YTick', [], 'Box', 'on');
    axis tight; % Tighten y-axis only
    set(gca, 'XLim', x_axis_range); % Explicitly set x-axis limits
    title(['Ch ', num2str(ch)], 'FontSize', 10); % Slightly larger font
end

% Add axis labels to the layout
xlabel(t, 'Frequency (Hz)', 'FontSize', 12); % Updated to frequency
ylabel(t, 'Amplitude', 'FontSize', 12);

% Minimal outer margins
t.OuterPosition = [0.02 0.02 0.96 0.96]; % Very tight edges
```

- Just like the plot in the time-domain, here we see a black line that represents the average power spectra across trials for each channel. The grey lines, which are not super noticeable, represent the power spectra for individual trials. Again, the reasoning for this is to potentially see if there is a trial within a channel that deviates considerably from the rest. The plot was truncated in the x-axis to 1-50 Hz, the fully plot would have information from 0 to 250 Hz (Nyquist frequency). 

| Visualizing Power Spectral Averaged Across Trials Within Channels (1-50 Hz) |
|-----------------------------------------------------------------------------|
| <img width="726" height="538" alt="Screenshot 2025-10-22 at 3 34 27 AM" src="https://github.com/user-attachments/assets/795163f8-9ab4-4a0b-9078-ebdf2513ff27" /> |


# Part 5: Visualizing Channel and Trial Data (Time) Summary Statistics

- The goal now is to visualize information from the mean and the variance of our data. We are particularly interested in this information from two different 'dimensions', the first is the **channels**, which are the rows (vectors) in our dataset, and the second is the trials, which are segments (matrices) of our full dataset. To obtain the mean and variances of these 'dimensions' we first need to transform the data a bit. We can use the `cat()` function to concatenate all of the trials into one long continuous trial- from there we can use the `reshape()` function to basically separate the data (kinda) into a vector that represents channels (`one_trial`) or a vector that represents a whole segment (`one_vec_per_trial`). Once in this layout, we can easily obtain the mean and variances from these vectors. 

- We can then standardize this information, specifically for the variances, by using z-scores and the median absolute deviation (MAD). They both are doing the same thing- producing a value that shows how far away these variances are from the average. We do this to easily detect outliers- for example if an individual channel has a variance that is really far from the mean of other channels- then that could indicate that the channel is noisy (has some artifacts embedded within it). Z-scores work best when the data are normally distributed but can become unreliable when this is not the case- thus, relying on MAD for non-normal distributions will give us much better results in identifying outliers. For our purposes we are tagging anything above the absolute value of 3 SD as an outlier. 

- The code below creates one figure that has 10 plots, which are displayed as a 2 x 5 grid. The first row contains information about the channels and the second row about the trials. The plots between channels and trials are essentially the same. The first two plots represent information about the channel means which should be centered to 0. The remaining three plots give information about the variance. In addition, the plots come with outlier detection and will highlight data points that exceed the 3 SD threshold. 

```
% Transform EEG data into a 3D matrix with trial as 3rd dimension
allTrials = cat(3, data.trial{:}); 

% Reshape data to get means and variances for channels and trials
one_trial = reshape(allTrials, chanNum, []); % Create one continuous trial
channel_mean = mean(one_trial, 2); % [32 × 1] vector
channel_variance = var(one_trial, 0, 2); % [32 x 1] vector

one_vec_per_trial = reshape(one_trial, [], 100); % Each trial is now a vector
trial_mean = mean(one_vec_per_trial, 1); % [1 × 100] vector
trial_variance = var(one_vec_per_trial, 0, 1); % [1 × 100] vector

% Convert variance into z-score of the variance
channel_variance_z = zscore(channel_variance);
trial_variance_z = zscore(trial_variance);

% Convert variance into MAD scores
channel_med_mad = mad(channel_variance, 1); % Median absolute deviation
channel_mad = (channel_variance - median(channel_variance)) / channel_med_mad;
trial_med_mad = mad(trial_variance, 1); % Median absolute deviation
trial_mad = (trial_variance - median(trial_variance)) / trial_med_mad;

% Set parameters for outlier SD
Outlier_SD = 3;

% Identify Outliers using Z-scores and MAD for Channels and Trials
outlier_chan_z = find(abs(channel_variance_z) > Outlier_SD);
outlier_chan_MAD = find(abs(channel_mad) > Outlier_SD *  1.4826);
outlier_trials_z = find(abs(trial_variance_z) > Outlier_SD);
outlier_trials_MAD = find(abs(trial_mad) > Outlier_SD * 1.4826);

% Create a plot for channel and trial information in the time-domain
figure;
set(gcf, 'Position', [100, 100, 1000, 600], 'Color', 'white'); % Fixed-size figure
t = tiledlayout(2, 5, 'TileSpacing', 'compact', 'Padding', 'tight'); % 2x5 grid

% Add main title
sgtitle('Channel and Trial Time-Domain Amplitude Summary Statistics', 'FontSize', 14, 'FontWeight', 'bold');

% Channel Plots (5 of them)
nexttile;
histogram(channel_mean)
title('Channel Mean')
nexttile;
plot(channel_mean, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Channel Mean')
nexttile;
histogram(channel_variance)
title('Channel Variance')
nexttile;
hold on;
plot(channel_variance_z, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_chan_z, channel_variance_z(outlier_chan_z), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_chan_z)
    text(outlier_chan_z(i), channel_variance_z(outlier_chan_z(i)) -.35, num2str(outlier_chan_z(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Channel Variance (Z-scores)')
nexttile;
hold on;
plot(channel_mad, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_chan_MAD, channel_mad(outlier_chan_MAD), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_chan_MAD)
    text(outlier_chan_MAD(i), channel_mad(outlier_chan_MAD(i)) -.55, num2str(outlier_chan_MAD(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Channel Variance (MAD)')

% Trial Plots (5 of them)
nexttile;
histogram(trial_mean)
title('Trial Mean')
nexttile;
plot(trial_mean, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Trial Mean')
nexttile;
histogram(trial_variance)
title('Trial Variance')
nexttile;
hold on
plot(trial_variance_z, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_trials_z, trial_variance_z(outlier_trials_z), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_trials_z)
    text(outlier_trials_z(i), trial_variance_z(outlier_trials_z(i)) -.35, num2str(outlier_trials_z(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Trial Variance (Z-scores)')
nexttile;
plot(trial_mad, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Trial Variance (MAD)')

% Minimal outer margins
t.OuterPosition = [0.02 0.02 0.96 0.96]; % Very tight edges
``` 

- Below we can visualize the 2 x 5 grid of the 10 plots. We see that from the 100 trials that number 47 may potentially be an outlier due to its variance. However, the results from MAD indicate that it is right below the threshold- thus to be conservative we will probably consider it as a not noise trial. 

| Channel and Trial Time Domain Summary Statistics |
|--------------------------------------------------|
| <img width="770" height="400" alt="Screenshot 2025-10-22 at 11 22 44 AM" src="https://github.com/user-attachments/assets/953f05c5-2b12-40cc-bc94-3bd056394d5e" /> |



# Part 6: Visualizing Channel and Trial Data (FFT) Summary Statistics

- This section is essentially identical to the graph that we covered in part 6. In all honesty, the code is basically exactly the same and produces a figure with a 2 x 5 grid where the top row represents channel information and the bottom trial information. Again, the first two plots relate to the means while the last three give information about the variance. However in this section, we are displaying information about the spectral properties of the channels and trials- so this is another way of examining the same data. 

```
% Transform EEG FFT data into a 3D matrix with trial as 3rd dimension
allTrials_fft = cat(3, data.fft{:}); 

% Reshape data to get means and variances for channels and trials
one_trial_fft = reshape(allTrials_fft, chanNum, []); % Create one continuous trial
channel_mean_fft = mean(one_trial_fft, 2); % [32 × 1] vector
channel_variance_fft = var(one_trial_fft, 0, 2); % [32 x 1] vector

one_vec_per_trial_fft = reshape(one_trial_fft, [], 100); % Each trial is now a vector
trial_mean_fft = mean(one_vec_per_trial_fft, 1); % [1 × 100] vector
trial_variance_fft = var(one_vec_per_trial_fft, 0, 1); % [1 × 100] vector

% Convert variance into z-score of the variance
channel_variance_z_fft = zscore(channel_variance_fft);
trial_variance_z_fft = zscore(trial_variance_fft);

% Convert variance into MAD scores
channel_med_mad_fft = mad(channel_variance_fft, 1); % Median absolute deviation
channel_mad_fft = (channel_variance_fft - median(channel_variance_fft)) / channel_med_mad_fft;
trial_med_mad_fft = mad(trial_variance_fft, 1); % Median absolute deviation
trial_mad_fft = (trial_variance_fft - median(trial_variance_fft)) / trial_med_mad_fft;

% Set parameters for outlier SD
Outlier_SD = 3;

% Identify Outliers using Z-scores and MAD for Channels and Trials
outlier_chan_z_fft = find(abs(channel_variance_z_fft) > Outlier_SD);
outlier_chan_MAD_fft = find(abs(channel_mad_fft) > Outlier_SD *  1.4826);
outlier_trials_z_fft = find(abs(trial_variance_z_fft) > Outlier_SD);
outlier_trials_MAD_fft = find(abs(trial_mad_fft) > Outlier_SD * 1.4826);

% Create a plot for channel and trial information in the time-domain
figure;
set(gcf, 'Position', [100, 100, 1000, 600], 'Color', 'white'); % Fixed-size figure
t = tiledlayout(2, 5, 'TileSpacing', 'compact', 'Padding', 'tight'); % 2x5 grid

% Add main title
sgtitle('Channel and Trial Frequency-Domain Amplitude Summary Statistics', 'FontSize', 14, 'FontWeight', 'bold');

% Channel Plots (5 of them)
nexttile;
histogram(channel_mean_fft)
title('Channel Mean')
nexttile;
plot(channel_mean_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Channel Mean')
nexttile;
histogram(channel_variance_fft)
title('Channel Variance')
nexttile;
hold on;
plot(channel_variance_z_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_chan_z_fft, channel_variance_z_fft(outlier_chan_z_fft), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_chan_z_fft)
    text(outlier_chan_z_fft(i), channel_variance_z_fft(outlier_chan_z_fft(i)) -.35, num2str(outlier_chan_z_fft(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Channel Variance (Z-scores)')
nexttile;
hold on;
plot(channel_mad_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_chan_MAD_fft, channel_mad_fft(outlier_chan_MAD_fft), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_chan_MAD_fft)
    text(outlier_chan_MAD_fft(i), channel_mad_fft(outlier_chan_MAD_fft(i)) -.55, num2str(outlier_chan_MAD_fft(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Channel Variance (MAD)')

% Trial Plots (5 of them)
nexttile;
histogram(trial_mean_fft)
title('Trial Mean')
nexttile;
plot(trial_mean_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Trial Mean')
nexttile;
histogram(trial_variance_fft)
title('Trial Variance')
nexttile;
hold on
plot(trial_variance_z_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
% Plot the outliers (if any)
plot(outlier_trials_z_fft, trial_variance_z_fft(outlier_trials_z_fft), 'or', 'MarkerSize', 12, 'LineWidth', 1.5);
% Plot the labels of the outliers
for i = 1:length(outlier_trials_z_fft)
    text(outlier_trials_z_fft(i), trial_variance_z_fft(outlier_trials_z_fft(i)) -.35, num2str(outlier_trials_z_fft(i)), ...
        'FontSize', 8, 'Color', 'r');
end
title('Trial Variance (Z-scores)')
nexttile;
plot(trial_mad_fft, '.', 'MarkerSize', 10, 'MarkerFaceColor', 'b', 'MarkerEdgeColor', 'b');
title('Trial Variance (MAD)')

% Minimal outer margins
t.OuterPosition = [0.02 0.02 0.96 0.96]; % Very tight edges
```

- When reviewing this plot we see that the results between it and the on generated from the time data look almost identical! Thus the interpretations from **part 5** will generalize to this section. 

| Channel and Trial Frequency Domain Summary Statistics |
|--------------------------------------------------|
| <<img width="770" height="400" alt="Screenshot 2025-10-22 at 11 23 56 AM" src="https://github.com/user-attachments/assets/42491699-45a2-4b38-b37d-0ac896c682eb" /> |


