# Overview

Here we will be going over the code used for the Spectral Analysis Project


### Q1: Generate 10 seconds of data at 1 kHz, comprising 4 sine waves with different 

We start by setting parameters to create four sine waves. These parameters are their frequencies (`frex`), their amplitudes (`amplit`), their phases (`phases`), and a time vector (`time`). The phases vector really does not matter but it is here regardless. We also have a variable for the sampling rate (`srate`) and the length of the signal (`N`).

We start by using a for loop to create sine waves that differ in their amplitudes, frequencies, and phases- this was possible since this information is saved into vectors in which each iteration a new element of that vector is chosen. We can use the `sum()` function to add the sine waves together and we specify the addition to be in the first dimension, which means to sum across rows (remember rows are always the first dimension when indexing a matrix). 

We then create two noise signals using the `randn()` function. This produces values at random from a normal distribution with a mean of 0 and standard deviation of 1. We can magnify the strength of the noise by multiplying these values with a constant- this noise matrix then gets added to the original signal. We do this twice to create a `littleNoise` and `lotsOfNoise` signal. 

We then plot the four signal we created, the signal without noise, the signal with little noise and the signal with a lot of noise. 

```
srate  = 1000;
frex   = [ 3 10 15 30 ];
amplit = [ 5 15  5  7 ];
phases = [ pi/8 pi pi/2 -pi/4 ];
time   = -1:1/srate:1;
N = length(time);

% create sine waves, first initialize to correct size
sine_waves = zeros(length(frex),length(time));

for fi=1:length(frex)
    sine_waves(fi,:) =  amplit(fi) * sin(2*pi*time*frex(fi) + phases(fi));
end

littleNoise =  sum(sine_waves,1) + 10 * randn(size(time));
lotsOfNoise =  sum(sine_waves,1) + 50 * randn(size(time));


figure(1), clf

% plot constituent sine waves (without noise)
for snum=1:4
    subplot(4,1,snum)
    plot(time, sine_waves(snum,:))
    title([ 'Sine wave component with frequency ' num2str(frex(snum)) ' Hz' ])
end
xlabel('Time (s)'), ylabel('Amplitude (arb.)')

% Plot the signal without noise
figure(2), clf
plot(time, sum(sine_waves,1))
title(['Times series with no noise'])

% plot summed sine waves with little noise
figure(3), clf
subplot(211)
plot(time, littleNoise)
title('Time series with LITTLE noise')

subplot(212)
plot(time,lotsOfNoise)
title('Time series with A LOT of noise')
```

| Sine Waves that Make up the Signal| Sine wave with no Noise | Sine wave with Noise
|-----------------------------------|-------------------------|----|
|<img width="553" alt="Screenshot 2025-02-24 at 3 56 04 PM" src="https://github.com/user-attachments/assets/1b98c5b1-098d-4d5b-a397-96154f04253b" /> | <img width="553" alt="Screenshot 2025-02-24 at 3 55 54 PM" src="https://github.com/user-attachments/assets/bf287726-970b-40da-8f8f-af329292f866" /> | <img width="553" alt="Screenshot 2025-02-24 at 3 55 44 PM" src="https://github.com/user-attachments/assets/c88269ca-240f-4a87-a63d-3953b6c6b35b" /> |



### Q2: Compute the power spectrum of the simulated time series (use FFT) and plot the results, 

This builds on the code that we created for 'Q1'. We have two signals from above, one with a little bit or noise and another with a lot of noise. We run `fft()` on both of these signals and use a for loop and if statement to do this. This could have been done easily by just writing two lines of code but w/e. We **normalize** the signals as we are already familiar with so we can end with the same units as the original signal. We then create the vector that contains the corresponding frequencies `hz = linspace(0, srate/2, floor(N/2)+1)`. To quickly explain this code- the `linspace()` function is telling me go from 0 to the nyquist (srate/2) in the correct number of **time points**, which is the length of the signal plus 1 to take into account the 0 we added. 

After that we plot the frequency spectrum for both signals. The for loop I guess is good because it keeps the code for the plotting short. 

```
figure(3), clf

for noisei=1:2
    
    % FFT
    if noisei==1
        f = 2*abs(fft(littleNoise))/N;
    else
        f = 2*abs(fft(lotsOfNoise))/N;
    end
    
    % compute frequencies in Hz
    hz = linspace(0, srate/2, floor(N/2)+1);
    
    % plot the amplitude spectrum
    subplot(2,1,noisei)
    plot(hz, f(1:length(hz)),'k','linew',2);
    xlabel('Frequencies (Hz)'), ylabel('Amplitude')
    set(gca,'xlim',[0 35],'ylim',[0 max(amplit)*1.2])
    
    if noisei==1
        title('FFT with LITTLE noise')
    else
        title('FFT with LOTS OF noise')
    end
end

```

| Power Spectrum for little and a lot of Noise |
|----------------------------------------------|
| <img width="553" alt="Screenshot 2025-02-24 at 4 04 26 PM" src="https://github.com/user-attachments/assets/e078187a-6f06-44a4-a51d-5ee73c9df976" /> |

There are two main takeaways from this graph. The first is focused on the little noise (top plot). We see that with little noise we can still accurately get the correct amplitudes of specific frequencies that were used to create the signal. The plot here matched with: `frex   = [ 3 10 15 30 ];` and `amplit = [ 5 15  5  7 ];`. Additionally we noticed that the time domain of this signal had a good amount of noise but here in the frequency domain we are able to take that noise and evenly spread it out across the different frequencies- diminishing it. The second takeaway is that this works only if there is not too much noise present in the data. For example, in the case where there is a lot of noise- it produces so much **broadband noise**. Like it is hard for us to know from the second plot that there was activity in the 3 and 15 Hz cause they look to be part of the noise.  


### Q3: Compute the power spectrum of data from electrode 7 in the laminar V1 data. 

We start by loading the 'v1_laminar.mat' file, which contains eegdata(`csd`), the sampling rate (`srate`) and the time vector (`timevec`). We then create an object to indicate which channel from the 16 we are interested in looking into (`chan2use`) and create a vector containing the length of the time vector (`N`). 

The goal of this script is to show how the **power** (same applies to amplitude) from running `fft()` differs when Fourier coefficients are calculated from each trial then averaged vs averaging all trials and then extracting one Fourier coefficient. 

We first start by calculating `fft()` **correctly** by indexing the eegdata we are interested in `csd(chan2use,:,:)`, this is all EEG data from channel 7 across time for all trials, and then we `squeeze()` it so that now it goes from three dimensions `[1 x M x N]`to two `[M x N]`, where the first dimension (row) corresponds to the EEG data across time points and the second dimension (column) corresponds to the EEG data from each trial! Thus this matrix is represents EEG data across time (rows) for each trial (columns). We then run `fft()` on this matrix and specify the second argument as `[]`, which means use all the data within the matrix, and the third argument as `1`, which means calculate a Fourier coefficient using all time points (1st dimension) for each column. We then divide the output by `N` as a first strep to normalize it and then we use the `abs()` function to get the magnitude, multiply it by 2 to get the amplitude and then square it to get **power**. Lastly, we take the mean of the columns, this create one vector where each time points represents the average power for each column (trials). 

The other approach is to index the EEG data like we did above and now we just take the `mean()` and use dimension 3 to indicate trials. This means we averaged all trials together. Next we do our first normalization technique, obtain the magnitude (`abs()`), normalize it again by multiplying by 2, and then squaring the values to calculate **power**. 

We then create the frequency vector: `hz = linspace(0,srate/2,floor(N/2)+1);`  

We end by creating some code that plots both versions.

```
% load the LFP data
load v1_laminar.mat

% pick which channel
chan2use = 7;
N = length(timevec);

% FFT of all trials individually (note that you can do it in one line!)
fourierspectSeparate = fft(squeeze(csd(chan2use,:,:)),[],1)/N;

% Then average the single-trial spectra together (average over trials, not over frequencies)
powspectSeparate = mean((2*abs(fourierspectSeparate)).^2, 2);


% now average first, then take the FFT of the trial average
powspectAverage  = (2*abs(fft(mean(csd(chan2use,:,:),3))/N)).^2;


% frequencies in Hz
hz = linspace(0,srate/2,floor(N/2)+1);


% now plot
figure(4), clf
set(gcf,'name',[ 'Results from electrode ' num2str(chan2use )])
subplot(211)
plot(hz,powspectSeparate(1:length(hz)),'linew',4)
set(gca,'xlim',[0 100])
set(gca, 'ylim',[0 30000])
xlabel('Frequency (Hz)'), ylabel('Amplitude')
title('Averaging done after FFT on each trial')

subplot(212)
plot(hz,powspectAverage(1:length(hz)),'linew',4)
xlabel('Frequency (Hz)'), ylabel('Amplitude')
set(gca,'xlim',[0 100])
set(gca, 'ylim',[0 30000])
title('FFT done on trial average')

```

We see interesting consequences from which approach is taken. For starters, the first approach is the **correct one**. This is because Fourier coefficients are robust to phase shifts in the signal. Thus, we can see more activity from different frequencies, especially if that activity is phased-locked. If instead we average everything into one trial, this essentially creates an ERP. A main disadvantage (could also be considered an advantage) is that information that is not phased-locked (which can include noise or real signals like gamma bursts) get attenuated- that is exactly what occurred here- thus its power spectrum is also attenuated. 

| Running FFT and then averaging vs Averaging and then FFT |
|----------------------------------------------------------|
| <img width="553" alt="Screenshot 2025-02-24 at 4 29 42 PM" src="https://github.com/user-attachments/assets/3d63cacc-04a6-49f2-ab35-028e13881a78" /> |


### Q4: Do the same as above but for electrode 1. 

We are going to skip it is not meaningful. 

```
```

### Q5: Fourier transform from scratch!

```
```

### Q6:

```
```

### Q7:

```
```

### Q8:

```
```





