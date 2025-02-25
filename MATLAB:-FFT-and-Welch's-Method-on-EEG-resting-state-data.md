# Overview


We have already done this before a couple of times- but this can function as a good review for FFT vs Welch's method on resting-state EEG data. We start by loading 'EEGrestingState.mat', which contains EEG data (`eegdata`) and the sampling rate (`srate`). We use this information to create a time vector (`timevec`) and we save the length of the signal into an object (`N`; another options is `pnts`). 


We then start by plotting the `eegdata`, which is EEG data from one channel in a time span of 120 seconds (1024 * 120 = 122,880 **time points**). The time vector is basically using the exact same math as this by taking the **number of time points** and dividing it by the sampling rate (`srate`) to create a vector that goes from 0 to 120 seconds. 

We then plot the EEG data- notes on this below.

We start by calculating the Fourier coefficients for the full signal with the `fft()` function. These complex numbers are then converted into a magnitude using the `abs()` function. We then normalize the magnitude by diving by the number of time points in the signal (length of the signal) and then multiplying by 2. We then convert this amplitude into power by squaring it. With our power information ready, we can create the frequency vector: `hz = linspace(0, srate/2, floor(N/2)+1);, where we start at 0, end at the nyquist frequency (srate/2), and get there in half the time points of the original signal plus 1 to account for us adding the 0. 

Now we can start with Welch's method. We create a variable to describe the window length. We create this variable as second x srate. What this means is that `winlength` will be a vector of **time points**, in which we can modify by how long in seconds we want the time window to be! Then we create `n0verlap`, which basically is how much overlap we want between the time windows. I wonder if instead of `nOverlap` being equal to `srate/2`, I wonder if it would make more sense to have it as `winlength/2`- that way it will always be 50% overlap no matter what the window length is. Anyway, we then create `winonsets`, which is a vector where each element represents the **time points** (indexing) of when the time window will start- this onset is created by the `n0verlap` value. We create a frequency vector specifically for using Welch's method: `hzW = linspace(0, srate/2, floor(winlength/2)+1);`, which is **much** smaller than the one we created for the FFT- which just shows how much less **frequency resolution** is present in this approach. 

We then create the Hann window which is a Gaussian like tapering window: `hannw = .5 - cos(2*pi*linspace(0,1,winlength))./2;`. As a quick refresher- this attenuates the signals at the end of the time window. While this is technically removing real signal data, we get it back on the next overlapping time window- so in that case it is okay. 

Now we start the **for loop**. The iterations are equal to the number of onset time windows we plan on having (`winonsets`). We then take the EEG data (signal) and we index it by the time window onsets. Remember, both the signal and the winonsets vectors are in **time points**, thus we can use the later to index the former without issues. The end of the segment we want is equal to the onset plus the length of the time window we already specified/fixed (`winlength`) minus one. This creates our data chunk, aka EEG data within the specified time window we want. We take this EEG signal and multiply it by the **Hann taper**, so now the ends of the signals become attenuated. We then run `fft()` on it, obtain the magnitude by using `abs()`, normalize the magnitude by dividing it by the length of the data chunk that was used (this is equivalent to `winlength`) and multiplying it by 2, producing the **amplitude**. Then we convert it to **power** by squaring it. Lastly, we take the power of this EEG segment and save it into a matrix, then the power spectrum of every following iteration gets added to this- creating an average power spectrum. 

Because we added several power spectrums together, we need to obtain an average of this- thus we divide it by the number of iterations in the **for loop**, which is the same as the length of time window onsets (`winonsets`). 

So then what we have is essentially ready to be plotted. There is something very interesting to point out- and that is that when plotting `eegpowW`, which contains the average power spectrum created through Welch's method- that it needs to be divided by 10 to be comparable with the output of the FFT. I am not sure what that is the case but it is present in the code and present in another example that basically uses this same dataset. This is likely some unexplained **normalization technique** that Mike x Cohen does not talk about in the videos. 

```
% load data
load EEGrestingState.mat
N = length(eegdata);

% time vector
timevec = (0:N-1)/srate;

% plot the data
figure(1), clf
plot(timevec, eegdata, 'k')
xlabel('Time (seconds)'), ylabel('Voltage (\muV)')


% one big FFT (not Welch's method)

% "static" FFT over entire period, for comparison with Welch
eegpow = (2*abs( fft(eegdata)/N )).^2;
hz = linspace(0, srate/2, floor(N/2)+1);

% "Manual" welch's method

% window length is seconds*rate
winlength = 1*srate;

% number of points of overlap
nOverlap = round(srate/2);

% window onset times
winonsets = 1:nOverlap:N-winlength;

% note: different-length signal needs a different-length Hz vector
hzW = linspace(0, srate/2, floor(winlength/2)+1);

% Hann window
hannw = .5 - cos(2*pi*linspace(0,1,winlength))./2;

% initialize the power matrix
eegpowW = zeros(1,length(hzW));

% loop over frequencies
for wi=1:length(winonsets)

    % get a chunck of data from this time window
    datachunk = eegdata(winonsets(wi):winonsets(wi)+winlength-1);

    % apply Hann taper to data
    datachunk = datachunk .* hannw;

    % compute its power
    tmppow = (2*abs(fft(datachunk)/winlength)).^2;

    % enter into matrix
    eegpowW = eegpowW + tmppow(1:length(hzW));

end

% divide by N
eegpowW = eegpowW / length(winonsets);

% % % Plotting 
figure(2), clf, hold on

plot(hz, eegpow(1:length(hz)),'k','linew',2)
plot(hzW, eegpowW/10,'r','linew',2)
set(gca,'xlim', [0 40])
xlabel('Frequency (Hz)')
legend({'"Static" FFT';'Welch''s method'})

```

On the left side we have the full EEG data for a 2 minute recording. The additional plots are the same signal at different 1 second segments. What is interesting here is how the EEG signal is **not stationary**, meaning that the frequency of the signal and its amplitude changes over time instead of being constant. Thus, if we use strictly `fft()` on this, our Fourier coefficients may not accurately capture this more complex signal, but using Welch's method with a taper can. 

| Full EEG Data | Random Zoom 1 | Random Zoom 2 | Random Zoom 3 |
|---------------|---------------|---------------|---------------|
| <img width="544" alt="Screenshot 2025-02-24 at 7 06 04 PM" src="https://github.com/user-attachments/assets/faae2a30-76b5-4a2b-980c-3dab02165b6f" /> | <img width="544" alt="Screenshot 2025-02-24 at 7 07 19 PM" src="https://github.com/user-attachments/assets/0918c1a8-39ca-4824-ba8c-c4c5a5776acc" /> |  <img width="544" alt="Screenshot 2025-02-24 at 7 08 38 PM" src="https://github.com/user-attachments/assets/702d08fb-c938-4845-98e3-029d3d608832" /> |  <img width="544" alt="Screenshot 2025-02-24 at 7 09 45 PM" src="https://github.com/user-attachments/assets/30c1f35a-3f35-4bea-96a0-9ec00c39764b" />

We see in the plot below that the power spectrum from FFT and from Welch's method look pretty similar. What makes the distinction is that the later is much more smoother. 


| FFT vs Welch's Method |
|-----------------------|
| <img width="544" alt="Screenshot 2025-02-24 at 8 02 18 PM" src="https://github.com/user-attachments/assets/73f4b293-8f86-4350-a9b1-652f2679f961" /> |

