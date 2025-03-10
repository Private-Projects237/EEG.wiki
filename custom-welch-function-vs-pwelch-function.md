## Welch Method Function Overview

A welch function was created as of right now named `welchx2`. This function takes in the parameters:
- signal
- sampling rate
- time window (seconds)
- time window overlap % 
- Output name

The `pwelch` function takes very similar argument:
- signal,
- time window (in data points)
- time window overlap (in data points)
- length of the signal (in data points; corresponds with adding zeros)
- sampling rate

## Example 1: Comparing the differences for a random signal

We start by creating a random signal. We then use both functions and plot their results to compare.

```
Fs = 500; % Example sampling rate in Hz
win = 2 * Fs; % 2-second window
noverlap = win / 2; % 50% overlap
nfft = win; % FFT length (can be adjusted)

% Generate example data
t = 0:1/Fs:10; % 10 seconds of data
x = sin(2*pi*10*t) + randn(size(t)); % 10 Hz sine wave with noise

% plot original signal
figure(1), clf
plot(t,x)
title('Original signal X', 'FontSize', 18)

% Compute power spectral density using pwelch
[Pxx, F] = pwelch(x, hann(win), noverlap, nfft, Fs);

% Use my welch function]
welchx2Out = welchx2(x,Fs,2,50, 'test')

% Create a table to compare
table(welchx2Out.hz', welchx2Out.powavg', F, Pxx)

% Plot to compare
figure(2), clf
plot(welchx2Out.hz, welchx2Out.powavg)
set(gca,'xlim',[0 40])
title('Welch Method of signal X using custom function', 'FontSize', 18)

figure(3), clf
plot(F, Pxx)
set(gca,'xlim',[0 40])
title('Welch Method of signal X using pwelch', 'FontSize', 18)
```

| Original Signal | welchx2 plot | pwelch plot |
|-----------------|--------------|-------------|
| ![Screenshot 2025-03-10 at 4 48 08 PM](https://github.com/user-attachments/assets/a4050c68-6158-4e81-bcd5-887ba8044168) | ![Screenshot 2025-03-10 at 4 48 24 PM](https://github.com/user-attachments/assets/7ea3919c-b9a5-4105-a645-71b2f9434d1a)|  ![Screenshot 2025-03-10 at 4 48 36 PM](https://github.com/user-attachments/assets/bb6d7394-924b-441d-8fa6-d2fcd1439b04) |


## Example 2: Comparing the differences for EEG data

The eegdata below is available in the EEG wiki repository. Also I think I labeled the graphs wrong but whocares.

```
% save eegdata into an object
dat = eegdata;

% plot original signal
figure(1), clf
plot(dat)
title('Original signal X', 'FontSize', 18)

% Set up parameters
Fs = 500;
win = 2 * Fs; % 2 sec time window in datapoints
noverlap = win / 2; % 50% overlap
nfft = win; % redundancy

% Compute power spectral density using pwelch
[Pxx, F] = pwelch(dat, hann(win), noverlap, nfft, Fs);

% My code version (Mike x Cohen)
Output = welchx2(dat,Fs,2,50, 'test');
F2 = Output.hz;
Pxx2 = Output.powavg;

% Create a table to compare
table(F,Pxx, F2', Pxx2')

% Let's plot them to check the difference
figure(1), clf
plot(F,Pxx)
set(gca,'xlim',[0 45])
title('PSD using Leos cumstom function', 'FontSize', 18)

figure(2), clf
plot(F2,Pxx2)
set(gca,'xlim',[0 45])
title('PSD using pwelch function', 'FontSize', 18)

```

| Original EEG signal | welchx2 plot | pwelch plot |
|-----------------|--------------|-------------|
| ![Screenshot 2025-03-10 at 4 58 31 PM](https://github.com/user-attachments/assets/f63b6b3b-8abc-4fd2-b3dc-ff40b487e048) |![Screenshot 2025-03-10 at 4 59 36 PM](https://github.com/user-attachments/assets/9a964e90-f814-434d-8322-2bc7066c7f68) | ![Screenshot 2025-03-10 at 4 59 54 PM](https://github.com/user-attachments/assets/86e28f55-a825-4181-9fb5-ddd174256929) |


## Conclusion

While the similarities are great, it makes more sense to use the `pwelch` function and integrate it into more complex functions to produce higher quality processing information. However, the custom made welch method function is still viable to understand the mechanisms taking place during the transformation of the EEG signal into the frequency domain. 



