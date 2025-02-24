# Overview
This page will contain all code related to Fourier transform. 



### The discrete-time Fourier transform

For this section we are actually running the **discrete Fourier transform** and the **fast Fourier transform**. This builds on information that we learned in the previous sections but there is a bit of a twist. This section is broken down into two parts, with the first part of the code explaining in detail the discrete Fourier transform just to have a sense of what is going on and the second part goes directly into the fast Fourier transform which is the fastest way to calculate the static power spectrum and requires the least amount of code. 

For the first section we start by building a signal (which we will be using for the second part as well). As mentioned multiple times, we are building a complex sine signal by using the parameters: sampling rate (`srate`), frequencies (`frex`), amplitude (`amplit`), time vector (`time`), and for phase we will keep it at 0 for now. As we learned above, to create a complex sine wave we would need to use Euler's formula and insert these parameters into the 'k' variable. HOWEVER, we are now going to do something different where we modify Euler's formula slightly by making the exponent **negative**. Additionally, the frequencies that create this complex sine wave must be specified in a specific way, unlike above where we chose some range seemingly random. Here the vector of frequencies length is equal to the number of time points in the vector, it starts at the value 0, and each value increases by 1 frequency. Additionally we use a new time vector to crease these complex sine waves which we called `fourierTime`. This time vector is the same length as the signal time vector but its max value is always 1! After creating these **complex Fourier sine waves** we use the dot product with them and the signal. This produces Fourier coefficients (complex numbers) in which we can extract the magnitude and phase information. Additionally, these complex numbers correspond to this vector of frequencies: `frequencies = linspace(0,nyquist,floor(N/2)+1)`. This will always be the case any time discrete Fourier transform or fast Fourier transform is done. Lastly, two **normalization** techniques are required to obtain the correct magnitudes. The first (which we are aware of) is to divide the Fourier coefficients by the length of the signal. Again, these coefficients are created by using the **dot product**, which is the sum of element wise multiplication. Thus we need to divide by the length of the signal to get an idea of what the average element wise multiplication is. Next, this is not explain in detail but the magnitude of the signal (obtained by using `abs()` on the Fourier coefficients) must be multiplied by the value 2. 

```
% generate multi-component sine wave (exactly as before)

% define a sampling rate
srate = 1000;

% some parameters
frex   = [ 3   10   5   15   35 ];
amplit = [ 5   15   10   5   7 ];

% define time...
time = -1:1/srate:1;

% now loop through frequencies and create sine waves
signal = zeros(1,length(time));
for fi=1:length(frex)
    signal = signal + amplit(fi)*sin(2*pi*time*frex(fi));
end


% The Fourier transform in a loop

%%% The goal of this section of code is to implement
%   the Fourier transform in a loop, as described in lecture.

N = length(signal); % length of sequence
fourierTime = (0:N-1)/N; % "time" used for sine waves
nyquist = srate/2; % Nyquist frequency -- the highest frequency you can measure in the data


% initialize Fourier output matrix
fourierCoefs = zeros(size(signal));

% loop over frequencies (SLOW)
for fi=1:N

    % create complex-valued sine wave for this frequency
    fourierSine = exp( -1i*2*pi*fourierTime*(fi-1) );

    % compute dot product between sine wave and signal (created in the previous cell)
    fourierCoefs(fi) = dot(fourierSine,signal);

end

% scale Fourier coefficients to original scale
fourierCoefs = fourierCoefs / N;

% These are the actual frequencies in Hz that will be returned by the
% Fourier transform. The number of unique frequencies we can measure is
% exactly 1/2 of the number of data points in the time series (plus DC).
frequencies = linspace(0,nyquist,floor(N/2)+1);



figure(7), clf
subplot(221)
plot(real(exp( -2*pi*1i*(10).*fourierTime )))
xlabel('time (a.u.)'), ylabel('Amplitude')
title('One sine wave from the FT (real part)')

subplot(222)
plot(signal)
title('Data')

subplot(212)
plot(frequencies,abs(fourierCoefs(1:length(frequencies)))*2,'*-')
xlabel('Frequency (Hz)')
ylabel('Amplitude (\muV)')
title('Amplitude spectrum derived from discrete Fourier transform')
```

The plot below shows the signal we created in the time domain (**data**) and its spectral properties in the graph below. Notice that we were able to reproduce the amplitude and frequency of the sine waves that comprise the signal!

| Signal and its Spectral Properties |
|------------------------------------|
| <img width="550" alt="Screenshot 2025-02-14 at 2 44 33 PM" src="https://github.com/user-attachments/assets/b9c22a5a-6abd-40e0-a3a0-c40f5e5a75c9" /> |


Above we described the discrete Fourier transform but in practice we should be using the fast Fourier transform (fft). It is extremly easy to use as well. We just use the function (`fft()`) on the signal and it instantly produces the fourier Coefficients, however, now we have an idea of what is going on in the background from the information above. Then we follow the same steps as above by normalizing the coefficients by dividing each one by the length of the signal and then multiplying the magnitude (`abs()`) by two. Additionally we still use the same vector of frequencies to understand what magnitude corresponds to which frequency: `frequencies = linspace(0,nyquist,floor(N/2)+1)`.     


```
% The fast-Fourier transform (FFT)

%%% The "slow" FT is important to understand and see implemented,
%   but in practice you should always use the FFT.
%   In this code you will see that they produce the same results.

% Compute fourier transform and scale
fourierCoefsF = fft(signal) / N;

subplot(212), hold on
plot(frequencies,abs(fourierCoefsF(1:length(frequencies)))*2,'ro')
set(gca,'xlim',[0 40])
```

| Signal and its Spectral Properties (`fft`)|
|-------------------------------------------|
| <img width="550" alt="Screenshot 2025-02-14 at 2 46 55 PM" src="https://github.com/user-attachments/assets/25e88462-8d30-4d81-9843-b7d70f457778" /> |

In the plot above, we see that using `fft()` leads us to the same magnitudes of the frequencies that make up the signal just as we arrived with discrete Fourier transform. 


### Fourier coefficients as complex numbers

The first part of this section is pretty redundant since we should know this by now. We start by creating three different signals, each having different amplitudes and phases but their frequencies are fixed to the value 6. We then calculate their Fourier coefficients using (`fft`) and normalize it by diving each coefficient by the length of the signal. Then we create the frequency vector: `hz = linspace(0,srate/2,floor(length(time)/2)+1);` and specifically obtain an index for when the frequency is equal to 6 (`hz6`). The point here is that when we print out the Fourier coefficient for frequency 6, we get a complex number (contains both a real and imaginary component), which on its own is not interpretable. However, as we already know, we can get the magnitude from this complex number by using the `abs()` function and then multiplying it by 2 to normalize it. Additionally we can get the signal's phase information by using the `angle()` function!

The second part of the section is more interesting because here we can see different ways to obtain the **magnitude** and **phase** of a Fourier coefficient (disclaimer: using `abs()` and `angle()` is still the better approach). Additionally there is something interesting to be mindful of. While the estimation of the magnitude/amplitude of the sine waves that make up the signal are accurate, the **phase** information is **only** accurate for the sine waves frequencies that make up the signal. Therefore, if there is a frequency that is not a part of the signal, then the computer will randomly come up with phase numbers! We can see this in the plot for the second section. Any phase values that are not associated with 6 Hz were made up by the computer. 

```
srate = 1000;
time  = (0:srate-1)/srate;
freq  = 6;

% create sine waves that differ in power and phase
sine1 = 3 * cos(2*pi*freq*time + 0 );
sine2 = 2 * cos(2*pi*freq*time + pi/6 );
sine3 = 1 * cos(2*pi*freq*time + pi/3 );

% compute Fourier coefficients
N = length(time);
fCoefs1 = fft(sine1) / N;
fCoefs2 = fft(sine2) / N;
fCoefs3 = fft(sine3) / N;

hz = linspace(0,srate/2,floor(length(time)/2)+1);

% find the frequency of our sine wave
hz6 = dsearchn(hz',freq);

% let's look at the coefficients for this frequency
disp([ '6 Hz Fourier coefficient for sin1: ' num2str(fCoefs1(hz6)) ])
disp([ '6 Hz Fourier coefficient for sin2: ' num2str(fCoefs2(hz6)) ])
disp([ '6 Hz Fourier coefficient for sin3: ' num2str(fCoefs3(hz6)) ])

% extracting the amplitude using pythagorian theorem
amp1 = sqrt( real(fCoefs1).^2 + imag(fCoefs1).^2 );
amp2 = sqrt( real(fCoefs2).^2 + imag(fCoefs2).^2 );
amp3 = sqrt( real(fCoefs3).^2 + imag(fCoefs3).^2 );

% extracting amplitude 

% % complex numbers as vectors in a polar plot

%%% Explore the concept that the Fourier coefficients are complex numbers,
%   and can be represented on a complex plane.
%   The magnitude is the length of the line, and the phase is the angle of that line.


% make polar plots of fourier coefficients
figure(8), clf
h(1) = polarplot([0 angle(fCoefs1(hz6))],[0 2*abs(fCoefs1(hz6))],'r');
hold on
h(2) = polarplot([0 angle(fCoefs2(hz6))],[0 2*abs(fCoefs2(hz6))],'b');
h(3) = polarplot([0 angle(fCoefs3(hz6))],[0 2*abs(fCoefs3(hz6))],'m');

% adjust the plots a bit
set(h,'linewidth',5)
legend({'sine1';'sine2';'sine3'})
```

| Polar Plot showing the Magnitude and Phase of three signals|
|------------------------------------------------------------|
| <img width="550" alt="Screenshot 2025-02-14 at 2 59 39 PM" src="https://github.com/user-attachments/assets/a9598df2-bf43-4388-ba83-a9b79a1a1452" /> |

The plot above is pretty self explanatory. Here we can visualize the magnitude and phase of the signals, which we were able to achieve by using `fft()`, some normalization techniques, and the `abs()` and `angle()` functions. 

```
% extract amplitude using Pythagorian theorem
amp1 = 2*sqrt( real(fCoefs1).^2 + imag(fCoefs1).^2 ); % hint: use the functions "imag" and "real"
amp2 = 2*sqrt( real(fCoefs2).^2 + imag(fCoefs2).^2 );
amp3 = 2*sqrt( real(fCoefs3).^2 + imag(fCoefs3).^2 );

% extract amplitude using the Matlab function abs
amp1 = abs( fCoefs1 );
amp2 = abs( fCoefs2 );
amp3 = abs( fCoefs3 );

% yet another possibility (the complex number times its conjugate)
amp1 = fCoefs1.*conj(fCoefs1);


figure(9), clf

% plot amplitude spectrum
subplot(211)
plot(hz,2*amp1(1:length(hz)),'ro-','linew',3), hold on
plot(hz,2*amp2(1:length(hz)),'bp-','linew',3)
plot(hz,2*amp3(1:length(hz)),'ks-','linew',3)
set(gca,'xlim',[freq-3 freq+3])
xlabel('Frequency (Hz)'), ylabel('Amplitude')

% and now for phase...

% extract phase angles using trigonometry
phs1 = atan2( imag(fCoefs1),real(fCoefs1) );
phs2 = atan2( imag(fCoefs2),real(fCoefs2) );
phs3 = atan2( imag(fCoefs3),real(fCoefs3) );

% extract phase angles using Matlab function angle
phs1 = angle( fCoefs1 );
phs2 = angle( fCoefs2 );
phs3 = angle( fCoefs3 );


% plot phase spectrum
subplot(212)
plot(hz,phs1(1:length(hz)),'ro-','linew',3), hold on
plot(hz,phs2(1:length(hz)),'bp-','linew',3)
plot(hz,phs3(1:length(hz)),'ks-','linew',3)
set(gca,'xlim',[freq-3 freq+3])
xlabel('Frequency (Hz)'), ylabel('Phase (rad.)')
legend({'sine1';'sine2';'sine3'})
```

| Amplitude of Frequencies and made up Phases |
|---------------------------------------------|
| <img width="550" alt="Screenshot 2025-02-14 at 5 07 39 PM" src="https://github.com/user-attachments/assets/fa21ee6e-9bbd-40fc-84cf-5003afcb9bc7" /> |


### Positive/Negative spectrum; amplitude scaling

Below we have code for a movie that shows the frequency of the sine waves get larger and larger (faster) up until the **Nyquist frequency**. On the top of the movie we will see the 'fraction of the sampling rate'- so when we get to .5 we will see that the frequencies will appear to decrease and it looks like things are slowing down. Technically, the sine waves ARE getting faster and faster- the issue is they are getting so fast that they appear to be slow because aliasing is occurring.  

```
% setup parameters
N     = 100;
fTime = ((1:N)-1)/N;
whichhalf = {'negative';'positive'};

% generate the plot
figure(10), clf
ploth = plot(fTime,ones(2,N),'linew',2);
titleh= title('.');
set(ploth(1),'color','b')
set(ploth(2),'color','r','linestyle','--')
xlabel('Time (norm.)'), ylabel('Amplitude')


% loop over frequencies
for fi=1:N

    % create sine wave for this frequency
    fourierSine = exp( -1i*2*pi*(fi-1).*fTime );

    % update graph
    set(ploth(1),'ydata',real(fourierSine));
    set(ploth(2),'ydata',imag(fourierSine));
    set(titleh,'String',[ num2str(fi/N) ' of fs (' whichhalf{(fi<N/2)+1} ')' ])

    pause(.1)
end

``` 

The goal of this section is to understand the logic behind the **two** normalization factors. Here we are creating a signal, a sinusoid wave with an amplitude of 2.5 and a frequency of 4. Here we are doing the **Fourier transform** in a loop (do not do this in practice), where we create a **complex sine wave (CSW)** and then take the dot product of that CSW and the original signal. This is done repeatedly to created **Fourier coefficients**, which are complex numbers. We can then extract the **magnitude** of these coefficients using the `abs()` function. We then create the **vector of frequencies** and lastly we plot this. 

Now the biggest advantage of simulating data is knowing what the results should be! We have two ground truths in this signal, we have the amplitude and the frequency. Obtaining the magnitude for the frequency is the easy part but we will not be able to obtain the correct amplitude for the signal if we forget about the two normalization techniques. The first is to divide by the number of time points that makes up the original signal (this is done before using `abs()`) and then the second is multiply the magnitude by two- since Fourier transform splits the amplitude by half- with one half of the amplitude going into the positive side and the other half going into the negative side. 

**HOWEVER**, we need to be mindful that while multiplying by two for the magnitude will give us the correct amplitude for almost all of the different frequency waves that make up the signal, this multiplication should **not** be done on the **direct current (DC)**. So we need to be very mindful of that. 

```
%%% The goal of this section of code is to understand the necessity and logic
%   behind the two normalization factors that get the Fourier coefficients
%   in the same scale as the original data.


% create the signal
srate  = 1000; % hz
time   = (0:3*srate-1)/srate; % time vector in seconds
pnts   = length(time); % number of time points
signal = 2.5 * sin( 2*pi*4*time );


% prepare the Fourier transform
fourTime = (0:pnts-1)/pnts;
fCoefs   = zeros(size(signal));

for fi=1:pnts
    % create complex sine wave and compute dot product with signal
    csw = exp( -1i*2*pi*(fi-1)*fourTime );
    fCoefs(fi) = sum( signal.*csw );
end

% extract amplitudes
ampls = abs(fCoefs/pnts);

ampls = 2*ampls;

% compute frequencies vector
hz = linspace(0,srate/2,floor(pnts/2)+1);

figure(11), clf
stem(hz,ampls(1:length(hz)),'ks-','linew',3,'markersize',10,'markerfacecolor','w')

% make plot look a bit nicer
set(gca,'xlim',[0 10])
xlabel('Frequency (Hz)'), ylabel('Amplitude (a.u.)')
```

| Correct Amplitude From Two Normalization Techniques |
|-----------------------------------------------------|
| <img width="550" alt="Screenshot 2025-02-17 at 10 37 11 PM" src="https://github.com/user-attachments/assets/8f96caa7-add8-4ec3-bf55-39539e90e7cc" /> |


Below we are modifying our original signal by adding each value within the signal by a specific constant. The mean of the original signal is 0. Thus, the addition of any constant to all values in the vector will result in the y-axis of the signal being shifted to the new mean. This is important because we can see that if we normalize all values within the `fft()` complex numbers vector, we will scale up the magnitude of the DC, even though it is supposed to be equal to the mean of the signal!

```
figure(12), clf

% NOTE: below is the same signal with (1) small, (2) no, (3) large DC
%       Is the amplitude spectrum accurate at 0 Hz???
signalX1 = fft(signal+2)             / pnts;
signalX2 = fft(signal-mean(signal))  / pnts;
signalX3 = fft(signal+10)            / pnts;

% extract amplitude properly
amplSigX1 = [ abs(signalX1(1)) 2*abs(signalX1(2:length(hz))) ];
amplSigX2 = [ abs(signalX2(1)) 2*abs(signalX2(2:length(hz))) ];
amplSigX3 = [ abs(signalX3(1)) 2*abs(signalX3(2:length(hz))) ];


% plot signals in the time domain
subplot(211)
plot(ifft(signalX1)*pnts,'bo-'), hold on
plot(ifft(signalX2)*pnts,'rd-'), hold on
plot(ifft(signalX3)*pnts,'k*-'), hold on
xlabel('Tme (ms)'), ylabel('Amplitude')


% plot signals in the frequency domain
subplot(212)
plot(hz,amplSigX1,'bo-','linew',2,'markersize',8), hold on
plot(hz,amplSigX2,'rd-','linew',2,'markersize',8)
plot(hz,amplSigX3,'k*-','linew',2,'markersize',8)

xlabel('Frequencies (Hz)'), ylabel('Amplitude')
legend({'original';'de-meaned';'increased mean'})
set(gca,'xlim',[0 10])
```

| Consequence of 'Normalizing' the DC |
|-------------------------------------|
| <img width="550" alt="Screenshot 2025-02-17 at 11 34 08 PM" src="https://github.com/user-attachments/assets/1eb616ad-55d7-4b3e-8ec5-b2b3403c356c" /> |

### Spectral analysis of resting-state EEG

We want to plot a **power spectrum** of the resting-state data. So we start by loading in some data using the `load EEGrestingState.mat`. It is always good to explore your data a bit. We can use the `whos` function in the command window to give us information about the objects in our workspace. 'eegdata' is a 1x122880 vector, which means we have time series data from one channel.

Next, let's create a time vector by starting at 0 and have it be the same length as the EEG data (minus one to keep it the same size since we introduced the value 0). Now this creates a **vector of indices**. This vector as is functions to as positions or references for your data. This next equation:

$`t = \frac{indices - 1}{f_{s}}`$

Is how we convert the **vector of indices** into a **time vector** by dividing it by the **sampling rate**. Again the minus one in the numerator is to keep the vector the same length as the data while accounting for the added value of 0. 

Next, we can plot this EEG signal by using the `plot()` function and having time on the x-axis and the signal/data on the y-axis.

```
clear
load EEGrestingState.mat

% create a time vector that starts from 0
npnts = length(eegdata);
time = (0:npnts-1)/srate;


% plot the time-domain signal
figure(13), clf
plot(time,eegdata)
xlabel('Time (s)'), ylabel('Voltage (\muV)')
zoom on
```

Below we have our EEG signal going from 0 to 120 seconds- so this is squishing everything in. We can zoom into different sections of the this graph to get a better idea of what is going on. In our first zoom we see relatively normal activity. There looks to be 9 oscillations in one second, indicating alpha frequency. We can also see little spikes all over the oscillations. This high frequency activity is likely **line noise**. 


| EEG Signal | Zooming into the data | Zooming in on noise |
|------------|-----------------------|---------------------|
| <img width="550" alt="Screenshot 2025-02-18 at 11 04 09 AM" src="https://github.com/user-attachments/assets/4da32835-7f18-4b5f-8a5a-2e5689cd7b9e" />  | <img width="550" alt="Screenshot 2025-02-18 at 11 06 52 AM" src="https://github.com/user-attachments/assets/51a756ec-bc4a-41e6-b5a4-1467816f959b" /> | <img width="550" alt="Screenshot 2025-02-18 at 11 08 10 AM" src="https://github.com/user-attachments/assets/31c1d4cc-7756-4e61-bd84-d76c1f49785b" /> |


The next lines of code are creating the **vector of frequencies**- which corresponds to the amplitudes extracted from the Fourier coefficients produces by using `fft()` on a signal. This output is then **normalized** by dividing by the number of time points in the signal and multiplying it by 2. This means that the amplitudes are in the correct units as the original signal. Lastly, we can square each amplitude to obtain **power**. 


```
% static spectral analysis
hz = linspace(0,srate/2,floor(npnts/2)+1);
ampl = 2*abs(fft(eegdata)/npnts);
powr = ampl.^2;

figure(14), clf, hold on
plot(hz,ampl(1:length(hz)),'k','linew',2)
plot(hz,powr(1:length(hz)),'r','linew',2)

xlabel('Frequency (Hz)')
ylabel('Amplitude or power')
legend({'Amplitude';'Power'})

% Optional zoomin in
set(gca, 'xlim', [0 30])
```

| Amplitude and Power Spectrum | Zoomed in Graph | Zooming in on low frequencies |
|------------------------------|-----------------|-------|
| <img width="550" alt="Screenshot 2025-02-18 at 11 26 12 AM" src="https://github.com/user-attachments/assets/64dd9654-a617-4895-b6e7-8fc52b9bc70a" /> | <img width="550" alt="Screenshot 2025-02-18 at 11 43 35 AM" src="https://github.com/user-attachments/assets/79b1f6a2-36d6-445b-81b1-e71745d1ef35" /> |  <img width="550" alt="Screenshot 2025-02-18 at 11 46 10 AM" src="https://github.com/user-attachments/assets/42a764c2-2319-4436-98b6-7e700d27ffc3" /> |


From the graph above, there are **three prominent features** in the power spectrum. First is the 1/f, meaning that power tends to decrease with increase frequency. The second is the narrow spikes at line frequencies- the most noticeable is the one at 50 Hz but there are a few others. **Line noise** is easy to distinguish from real activity because we know at what activity it is at. The third feature is deviations from the 1/f, which we see in the lower frequencies. 

In the zoomed in graph, we can see a **deviation** from the 1/f at around 10 Hz. This indicates the presence of rhythmic activity. 

We can also zoom in on low frequencies. Again, we are interested in deviations from 1/f. Here it looks like there with the spike around .5 Hz. HOWEVER, most likely is that this is just showing part of the 1/f spectrum that was **filtered out** (high-pass filtered) during the preprocessing portion. 

Going back to the second plot, we can visually see the difference between the **amplitude** spectrum and the **power spectrum**. Because we are squaring the amplitude values to get power- the consequence is that large values get larger while relatively smaller values do not get as large. However, in this case we get a reversal because the amplitude values are less than one. Therefore, the relative large values only get a little bit smaller while the smaller values get relatively much more smaller. Again the key difference between the amplitude and power spectrum is that the amplitude spectrum highlights subtle differences (much more noticeable deviation from 1/f) while the power spectrum  highlights the most **prominent** features of the signal. Example: the 15 Hz peak gets much much smaller as power than amplitude. Neither one is correct/incorrect or better or worse. 


### Quantifying alpha power over the scalp

We start by loading the data and then inspecting it. This is an actual EEG structure with the fields we would expect in MATLAB. What we want to do is computer the power spectrum of **each epoch separately**. Then we average the power spectrum together. The first thing we do is convert the data into 'double'. This gives us more information/precision at the cost of calculation times and data size increases. Then we want to computer the power for each channel. Let's think about exactly what this means- we know from previous examples that running `fft()` on a signal returns a vector the same size as the original signal that is comprised of complex numbers known as **Fourier Coefficients**. Thus, for our purposes this is what we want for each trial (~2 second segments) and for each channel (64 of them). What is getting `fft()` is the signal itself which are the data points (`EEG.pnts` or the second dimension of the EEG.data). Our first approach to calculate this might be to do a for loop within a for loop- this is valid and works. HOWEVER, a shortcut that we can use us also the `fft()` since it supports matrices that are split across trials just as well as vectors. Thus, we can use the function `fft(EEG.data, [], 2)`, this performs fast Fourier transform on the second dimension of the EEG data. The second argument is to limit the number of Fourier coefficients to produce, by setting it as empty it calculates all of them. After we have our Fourier coefficients for each trial, we divide by the number of time points and then multiply by two to obtain the amplitude in the correct units. Then we square the amplitudes to calculate power. Lastly, we average power across trials to end with an average power spectrum!

We can then plot the power spectrum for each channel at a specified frequency (x-axis).

```
% Load the data
clear
load restingstate64chans.mat

% convert to double-precision
EEG.data = double(EEG.data);


% can do it in a loop, or all at once, specifying to compute the FFT over
% the second dimension (time)
chanpowr = ( 2*abs( fft(EEG.data,[],2) )/EEG.pnts ).^2;

% then average over trials
chanpowr = mean(chanpowr,3);

% vector of frequencies
hz = linspace(0,EEG.srate/2,floor(EEG.pnts/2)+1);


% do some plotting
% plot power spectrum of all channels
figure(15), clf
plot(hz,chanpowr(:,1:length(hz)),'linew',2)
xlabel('Frequency (Hz)'), ylabel('Power (\muV)')
```
| EEG Structure | Power Spectrum for each Channel |
|---------------|---------------------------------|
| <img width="441" alt="Screenshot 2025-02-18 at 12 02 10 PM" src="https://github.com/user-attachments/assets/868d0cc2-f7ca-44a7-b654-0ddf9f917d2c" /> | <img width="549" alt="Screenshot 2025-02-18 at 12 35 16 PM" src="https://github.com/user-attachments/assets/7a89bd42-a162-4c51-b0cb-26cfd25f1133" /> |

It is always good to familiarize ourselves with the EEG structure. In this case, we have 64 channels (`EEG.nbchan`), 63 trials (`EEG.trials`), and 2048 data points (`pnts`). Our sampling rate, or the number of data collected every second, is 1024 (`EEG.srate`). If we remember the formula for converting an indices vector into a time vector, we divide the number of indices (subtract by 1 since we include 0) by the sampling rate- thus using this math we know that the EEG recording is slightly under 2 seconds which is confirmed in `EEG.xmax`. Our times vector is already present in the data and it is the same size as the number of data points (`pnts`). Lastly and probably the more important part- we have the `EEG.data` where we see that the dimension follow `EEG.nbchan` x `EEG.pnts` x `EEG.trials`. 

For the second plot, we have the y-axis cut off at 50 power but it actually goes up to 800! Anyway, what is interesting to note is some variability but also consistency across the channels. Some channels have a lot of low frequency power. We see a pretty robust alpha peak at around 10-11 Hz, we also see that it is more prominent in some channels and less in others. Also, we can see a little peak at 20-25 Hz but only applies to like 3 channels. Now this plot is limited- it tells us that some channels have more power for the alpha peak than others but we do not know which ones!

So what we can do instead is create a **topographical map**. First, we need to change the data by averaging power within the frequency band 8-12. This is because doing so will give us a more robust output (is not as influenced by noise)!

We start by picking the range of values that will represent the upper and lower portion of alpha. These values are not indices- instead they have Hz units that we are interested in. What we can so is use `dsearchn` function which will give us the column numbers (indices) of where 8 and 12 Hz are located. With this information (corresponding indices to the frequencies we care about), we can extract the power values between 8 and 12 Hz and then average them.

Lastly, we can use the function `topoplotIndie` to plot the distribution of alpha power across the electrodes. 

```
% boundaries in hz
alphabounds = [ 8 12 ];

% convert to indices
freqidx = dsearchn(hz',alphabounds');


% extract average power
alphapower = mean(chanpowr(:,freqidx(1):freqidx(2)),2);

% and plot
figure(16), clf
topoplotIndie(alphapower,EEG.chanlocs,'numcontour',0);
set(gca,'clim',[0 6])
colormap hot

```

| Topographical Map of Alpha |
|----------------------------| 
| <img width="549" alt="Screenshot 2025-02-18 at 12 49 38 PM" src="https://github.com/user-attachments/assets/639a9731-770d-4e2f-83c8-8ac2be43f67d" /> |

Now this topographical map is different from what we were introduced with ERPs. Here we are plotting power (not microVolts) of the alpha frequency band across the scalp- there is no time dimension involved here at all. We can see that power is much more present in the occipital region than other regions, with the exception of the very frontal channels but that may be related to noise. 

### Reconstruct a signal via inverse FFT

Here we start by creating a signal. We set the parameters that we care for such as the sampling rate (`srate`), the time vector (`time`), and the frequencies (`frex`). We start by creating a signal from summing several sine waves of different frequencies and amplitudes. After our signal is created, we use `fft()` to get the Fourier coefficients (FC). Now we can start working backwards.

We create a new time vector called `Fouriertime` (**normalized time**), it is the same length as the signal (`N`) and we subtract it by one since we include the value 0 into it. This Fourier time will be used to create the **template complex sine waves (TCSW)**, with an amplitude of 1 and phase of 0. These TCSW will be multiplied to each FC, one by one, and their product will all be summed together. This will be known as the `reconSignal `. 

Lastly, we plot both the original signal and the constructed signal and see that they are both identical!


```
% define a sampling rate and time vector
srate = 1000;
time  = -1:1/srate:1;

% frequencies
frex = [ 3 10 5 15 35 ];


% now loop through frequencies and create sine waves
signal = zeros(1,length(time));
for fi=1:length(frex)
    signal = signal + fi * sin(2*pi*time*frex(fi));
end

% on to the ift!

%%% Here you will invert the Fourier transform,
%   by starting from Fourier coefficients and getting back into the time domain.

N           = length(signal); % length of sequence
fourierTime = (0:N-1)/N;      % "time" used for sine waves

reconSignal = zeros(size(signal));
fourierCoefs = fft(signal)/N;

% loop over frequencies
for fi=1:N

    % create coefficient-modulated sine wave for this frequency
    % Note: this is a complex sine wave without the minus sine in the exponential.
    fourierSine = fourierCoefs(fi) * exp( 1i*2*pi*(fi-1)*fourierTime );

    % continue building up signal...
    reconSignal = reconSignal + fourierSine;
end

% note: in practice, the inverse Fourier transform should be done using:
%reconSignal = ifft(fourierCoefs) * N;

figure(17), clf
plot(time, real(reconSignal),'.-')
hold on
plot(time, signal,'ro')
zoom on % inspect the two signals

legend({'reconstructed';'original'})
```

| Original and Reconstructed Signal |
|-----------------------------------|
|  <img width="545" alt="Screenshot 2025-02-18 at 1 48 55 PM" src="https://github.com/user-attachments/assets/9dcce9ef-475b-42aa-9211-278391a26df9" /> |


### Frequency resolution and zero padding

The following code creates a single graph that embeds three different types of sine waves together. I found this confusing so instead I gave each one their own graph.


```
% temporal parameters
srates  = [100 100 1000];
timedur = [  1  10    1];


freq    =     5; % in Hz
colors  = 'kmb';
symbols = 'op.';


figure(18), clf
legendText = cell(size(timedur));
for parami=1:length(colors)

    % define sampling rate in this round
    srate = srates(parami); % in Hz

    % define time
    time = -1:1/srate:timedur(parami);

    % create signal (Morlet wavelet)
    signal = cos(2*pi*freq.*time) .* exp( (-time.^2) / .05 );

    % compute FFT and normalize
    signalX = fft(signal)/length(signal); % This actually does NOT matter at all
    signalX = signalX./max(signalX); % Forces amplitude to be 1 no matter what

    % define vector of frequencies in Hz
    hz = linspace(0,srate/2,floor(length(signal)/2)+1);


    % plot time-domain signal
    subplot(211)
    plot(time,signal,[colors(parami) symbols(parami) '-'],'markersize',10,'markerface',colors(parami)), hold on
    set(gca,'xlim',[-1 1])
    xlabel('Time (s)'), ylabel('Amplitude')
    title('Time domain')

    % plot frequency-domain signal
    subplot(212), hold on
    plot(hz, abs(signalX(1:length(hz))),[colors(parami) symbols(parami) '-'],'markersize',10,'markerface',colors(parami))
    xlabel('Frequency (Hz)'), ylabel('Amplitude')
    title('Frequency domain')

    legendText{parami} = [ 'srate=' num2str(srates(parami)) ', N=' num2str(timedur(parami)+1) 's' ];
end

legend(legendText)
zoom
```

Below we have three graphs- each representing temporal (time domain) and frequency resolution at different sampling rates and time points. Quick review- the **sampling rate** is how many data points are collected every second and **time points** are how much data was used to create the segment that `fft()` was used on. Another important thing to mention, the higher the sampling rate, the wider range of frequencies become available due to the **Nyquist frequency**. 

Let's start by first identifying the condition that has the best **temporal resolution**, which means which plot provides the most data points in the time domain. This is pretty straight forward and it will be the plot with the highest sampling rate since it is collecting more data points every second compared to signals with lower sampling rates.

The next question is a bit tricky, which plot contains the best **frequency resolution**? At first instinct we might save plot 3 because it has the largest sampling rate, which would make us believe more data points taken in one second will lead to more data in the frequency domain. However, this is **not** the case. The higher the sampling rate is, the broader the frequency spectrum must be due to Nyquist frequency. Below we see that the x-axis (frequency) for the plots with a sampling rate of 100 ends at frequency 50. However, the plot with a sampling rate of 1000 ends at frequency 500- thus spreading out the data points in the frequency domain. However, **time** or duration of segment plays a very interesting role here. The longer the segment- the more data points are introduced into the signal which forces more data points to be available in the frequency domain. Thus, we see below the signal that is 10 seconds long has much better frequency resolution due to the more data points available!


| 100 srate and 2 sec | 100 srate and 10 sec | 1000 srate and 2 sec |
|---------------------|----------------------|----------------------|
| <img width="558" alt="Screenshot 2025-02-20 at 6 57 43 PM" src="https://github.com/user-attachments/assets/6babfb76-6502-4401-b444-02b67e756410" /> |  <img width="558" alt="Screenshot 2025-02-20 at 6 58 50 PM" src="https://github.com/user-attachments/assets/e0f771cc-bac6-44f1-bb62-2ebdff79a8a3" /> |  <img width="558" alt="Screenshot 2025-02-20 at 6 59 36 PM" src="https://github.com/user-attachments/assets/a75759ec-c1b2-4590-a3a5-131b78356a23" />  |


The second part of this code teaches us how to do **zero-padding**. Continuing from what we learned above- introducing more time points into the signal will produce higher frequency resolution in the frequency domain. We can accomplish this in two ways- one is by making the segments longer, which adds more time points into the signal. The other is by adding zeros at the end of the signal, which basically makes the signal longer by adding more time points, which will increase the frequency resolution for the range of frequencies that come before the zeros. 


In the code below, we are creating a signal that when plotted has very poor frequency resolution. This is because there are 14 values in the signal ('signal'). We then run `fft()` on this signal to calculate the Fourier coefficients, however, this time we are making use of the second argument within `fft()`, which when used correctly will introduce zeros to the end of the signal. The way this parameter works is by setting how long the frequency range will be. If set to a value less than the signal, then only part of the signal will be used for the fft. However, if we use a value larger than the length of the signal, then that difference corresponds to the number of zeros added.

Therefore, we see that 'signalX2' had 10 zeros added to it and 'signalX3' had 100 zeros added to it. Also to clarify, 'signalX', 'signalX2', and 'signalX3' are Fourier coefficients. Now then, we then use `ifft()` on the Fourier coefficients to convert that information to the time domain. This makes sense, since adding zeros to a signal only works in that signals frequency domain- thus after this is done it must be converted back into the time domain. 



```
figure(19), clf

signal  = [ 1 0 1 2 -3 1 2 0 -3 0 -1 2 1 -1];

% compute the FFT of the same signal with different DC offsets
signalX1 = fft(signal,length(signal))     / length(signal);
signalX2 = fft(signal,length(signal)+10)  / length(signal);
signalX3 = fft(signal,length(signal)+100) / length(signal);% zero-pad to 100 plus length of signal!

% define frequencies vector
frex1 = linspace( 0, .5, floor(length(signalX1)/2)+1 );
frex2 = linspace( 0, .5, floor(length(signalX2)/2)+1 );
frex3 = linspace( 0, .5, floor(length(signalX3)/2)+1 );


% plot signals in the time domain
subplot(211)
plot(ifft(signalX1)*length(signal),'bo-'), hold on
plot(ifft(signalX2)*length(signal),'rd-'), hold on
plot(ifft(signalX3)*length(signal),'k*-'), hold on
xlabel('Time points (arb. units)')

% plot signals in the frequency domain
subplot(212)
plot(frex1,2*abs(signalX1(1:length(frex1))),'bo-'), hold on
plot(frex2,2*abs(signalX2(1:length(frex2))),'rd-')
plot(frex3,2*abs(signalX3(1:length(frex3))),'k*-')

xlabel('Normalized frequency units'), ylabel('Amplitude')
legend({'"Native" N';'N+10';'N+100'})
```

Here we can see the effect of adding zeros to this signal. Starting with the time domain- the inclusion of the zeros **increases the length of the signal**. It's hard to tell with the graph below but there are three signals embedded on top of each other- the first is the same signal that stops exactly at 14 time points, another (red dots) that stops at 20 something time points, and the last one that stop near 115 time points. All of those additional time points are just 0's. 

In the bottom graph we can see the effect of zero padding on the frequency resolution. We see that the more zeros added that the better and more curvy the graph becomes to look. However, there is a consequence to adding too many zeros, which is clearly seen in .4 for the normalized frequency units. The curves of the red and black should be following that of the blue, but instead it just decided to go down in amplitude. Additionally we see distortion in the zero padded frequency signals at 0.35. Thus we need to be mindful to not add too many because sometimes they introduce noise into the data rather than make it clearer. 


| Zero Padding to Increase Frequency Resolution + Consequences |
|--------------------------------------------------------------|
| <img width="558" alt="Screenshot 2025-02-20 at 7 50 21 PM" src="https://github.com/user-attachments/assets/c91a380a-4a41-4116-b9c8-a945ccaea3de" /> |


### Examples of sharp nonstationaries on power spectra

We start by setting our parameters to create sine waves. These parameters are the sampling rate (`srate`), the time vector (`t`), the length of the time vector/signal (`n`), amplitudes (`a`), and the frequencies (`f`). The line of code to create 'timechunks' is essentially a vector that is the length as the number of amplitudes + 1, that starts at 1 and ends at the length of the signal. Thus it goes up by values that get it from 1 to 10001 in 5 steps. 

We are essentially using 'timechunks' to set locations in the signal that we will construct where we expect the sine wave to change dramatically, such as increasing/decreasing in amplitude and/or increasing/decreasing in frequency. We then obtain the Fourier coefficients of this **nonstationary** signal and plot both the creating signal and its power spectrum. 

Making sense of the power spectra becomes **very difficulty** when there are sharp-nonstationary signals. 

```
% simulation parameters
srate = 1000;
t = 0:1/srate:10;
n = length(t);

a = [10 2 5 8];
f = [3 1 6 12];

timechunks = round(linspace(1,n,length(a)+1));

signal = 0;
for i=1:length(a)
    signal = cat(2,signal,a(i)* sin(2*pi*f(i)*t(timechunks(i):timechunks(i+1)-1) ));
end

signalX = fft(signal)/n;
hz = linspace(0,srate/2,floor(n/2)+1);

figure(20), clf
subplot(211)
plot(t,signal)
xlabel('Time'), ylabel('amplitude')

subplot(212)
plot(hz,2*abs(signalX(1:length(hz))),'s-','markerface','k')
xlabel('Frequency (Hz)'), ylabel('amplitude')
set(gca,'xlim',[0 20])
```

In the graph below, we can see the signal that we created in the time domain (top) and how that is reflected in the amplitude spectrum. Visually the amplitudes do not seem to correspond with that of the original signals. 

Imagine we saw the frequency domain activity and not the original signal and we had to think about what the original signal looked like. I would have said a sine wave that was consistent in which it was made up of a few dominant frequencies along with some broad noise. However, we clearly see that the original does not look like that. Additionally, we see that there are some amplitudes in frequencies near to the frequencies that exist in our data, and this is a consequence of the transient movement. 

| Time and Frequency Domain |
|---------------------------|
|  <img width="558" alt="Screenshot 2025-02-20 at 9 06 34 PM" src="https://github.com/user-attachments/assets/ef5edb44-92f9-46e7-8d22-22cabec6789b" /> |

Here we have another example where we have a massive shift in amplitude in the signal. We start by creating 'x', which is basically a vector of many 0's followed by many 1's. A sine wave is then added to this signal. We already know that adding constants to a signal increases/decreases the mean- thus we will expect a signal where for the first half it will have a mean of 0 and then in the second half go up and have a mean of 1- so it shifts upwards. 


```
x = (linspace(0,1,n)>.5)+0; % +0 converts from boolean to number

% uncommenting this line shows that nonstationarities
% do not prevent stationary signals from being easily observed
x = x + .08*sin(2*pi*6*t);

% plot
figure(21), clf
subplot(211)
plot(t,x)
set(gca,'ylim',[-.1 1.1])
xlabel('Time (s.)'), ylabel('Amplitude (a.u.)')

subplot(212)
xX = fft(x)/n;
plot(hz,2*abs(xX(1:length(hz))))
set(gca,'xlim',[0 20],'ylim',[0 .1])
xlabel('Frequency (Hz)'), ylabel('Amplitude (a.u.)')
```

Below we have an oscillating signal where at the midpoint the amplitude of the signal is shifted up. Notice that looking at the time down- and at the underlying code for the sinusoid wave, that it's frequency is fixed to the value 6. However in the amplitude spectrum- we see that while there is a peak for the 6 Hz, we also have this large amplitude for the lower frequencies- it looks like someone introduced 1/f noise into the data. This is because that's how `fft()` captures a 'step' in the data. Overall we can still recover the amplitude of the sine wave we are interested in but still the rest of the stuff is just noise. The point of this is that `fft()` works very well when the signals are **stationary** and weird stuff occurs when it is not. 

| Drastic shift in Amplitude |
|----------------------------|
| <img width="558" alt="Screenshot 2025-02-20 at 9 22 38 PM" src="https://github.com/user-attachments/assets/6f9bc363-c862-4c39-bb78-1e70336ec69a" /> |


### Examples of smooth non stationarities on power spectra 


For this next section we are creating two sine waves with the same parameters we use to create sine waves. What diffentiates these sine waves is how we go about create amplitude vector (`ampl1` and `ampl2`). For the former, we use the `linespace()` function to basically create a vector that increases from 1 to 10 in small increments. The **dot product** between this amplitude vector and a sin wave is then computed. What does this do? Well essentially it changes the amplitude of the sine wave over time, by going from smaller to larger. The second sine wave does not have this- it is **stationary**. We then use `fft()` to calculate the Fourier coefficients and plot both signals and their amplitude spectrum. 


```
srate = 1000;
t = 0:1/srate:10;
n = length(t);
f = 3; % frequency in Hz

% sine wave with time-increasing amplitude
ampl1 = linspace(1,10,n);
% ampl1 = abs(interp1(linspace(t(1),t(end),10),10*rand(1,10),t,'spline'));
ampl2 = mean(ampl1);

signal1 = ampl1 .* sin(2*pi*f*t);
signal2 = ampl2 .* sin(2*pi*f*t);


% obtain Fourier coefficients and Hz vector
signal1X = fft( signal1 )/n;
signal2X = fft( signal2 )/n;
hz = linspace(0,srate,n);

figure(22), clf
subplot(211)
plot(t,signal2,'r','linew',2), hold on
plot(t,signal1,'b' ,'linew',2)
xlabel('Time'), ylabel('amplitude')

subplot(212)
plot(hz,2*abs(signal2X(1:length(hz))),'ro-','markerface','r','linew',2)
hold on
plot(hz,2*abs(signal1X),'bs-','markerface','b','linew',2) % Changed to blue

xlabel('Frequency (Hz)'), ylabel('amplitude')
set(gca,'xlim',[1 7])
legend({'Stationary';'Non-stationary'})

```

Here we can see the two signals with created- with one increase in amplitude over time (blue) and the other being stationary (red). When plotting amplitudes of their frequencies, we see that for the most part they look similar. There really is no way to determine from the frequency domain that the original signal has an increasing amplitude! Instead the reported amplitude just becomes an average of the amplitude over time. With the addition of some noise in the frequencies near it. 



| Amplitude Spectrum and Stationary and Nonstationary Amplitudes |
|----------------------------------------------------------------|
| <img width="558" alt="Screenshot 2025-02-20 at 10 38 31 PM" src="https://github.com/user-attachments/assets/03d6702c-da46-46e7-acc1-de43d28b6987" /> |


The plot below is identical to the one above except it is now more zoomed in on the frequency domain. There is a huge **limitation** to using line graphs, and that's that it assumes or represents nearby frequencies to also having amplitudes that does not exist in the actual data! For example, in the time domain we see there is only one amplitude corresponding with one frequency for the amplitude stationary signal. However, in the frequency domain, we see that amplitude 2.95 has a frequency of almost 3. Honestly, this looks really small to me to make a difference but it just might in some type of analysis. However, in real data this doesn't matter that much because we will tend to have higher frequency resolution. 

| Limitations of line plots on Power Spectra |
|--------------------------------------------|
|  <img width="558" alt="Screenshot 2025-02-20 at 10 58 16 PM" src="https://github.com/user-attachments/assets/0aa7c78b-ab3e-48e9-ad5d-7cd2d341c786" /> |


Now we are going to create **frequency nonstationaries**. There is a formula for creating these types of signals, which we are doing here. So what is going to happen is that 'signal1' is going to have a time varying frequency from 2 Hz up to 10 Hz and 'signal2' is going to be stationary with a frequency in the middle of those two, aka 6 Hz. 


```

f  = [2 10];
ff = linspace(f(1),mean(f),n);
signal1 = sin(2*pi.*ff.*t);
signal2 = sin(2*pi.*mean(ff).*t);


signal1X = fft(signal1)/n;
signal2X = fft(signal2)/n;
hz = linspace(0,srate/2,floor(n/2));

figure(23), clf

subplot(211)
plot(t,signal1), hold on
plot(t,signal2,'r')
xlabel('Time'), ylabel('amplitude')
set(gca,'ylim',[-1.1 1.1])

subplot(212)
plot(hz,2*abs(signal1X(1:length(hz))),'.-'), hold on
plot(hz,2*abs(signal2X(1:length(hz))),'r.-')
xlabel('Frequency (Hz)'), ylabel('amplitude')
set(gca,'xlim',[0 20])
```

So we see for the stationary signal we have one large peak at 6 Hz, which is to be expected. For the second wave, what we expect is for the frequency to start slow and then it starts to get faster and faster. Looking at the frequency domain, we see that this is emulated there, with a flat amplitude corresponding to a sine wave that is increasing in frequency up to a certain point. What is interesting is that the **amplitude is considerably** lower about what it should be. Since there are several frequencies that are present for such a brief time, the less accurate the amplitude will become in the frequency domain. 


| Stationary and Nonstationary frequency wave|
|--------------------------------------------|
| <img width="558" alt="Screenshot 2025-02-20 at 11 23 06 PM" src="https://github.com/user-attachments/assets/34447c6c-570c-4304-aeb1-0e7140445a54" /> |


Now we will discuss **rhythmic non-sinusoidal** time series signals. Rhythmic means there are oscillations that are occurring across time but their are not sinusoidal because the curves that are being made are not smooth like typical sinusoid waves. Instead, there are **harmonic components** in the signal that prevent this. 



```
% parameters
srate = 1000;
time  = (0:srate*6-1)/srate;
npnts = length(time);
hz = linspace(0,srate,npnts);

% various mildly interesting signals to test
signal = detrend( sin( cos(2*pi*time)-1 ) );
signal = sin( cos(2*pi*time) + time );
signal = detrend( cos( sin(2*pi*time).^4 ) );


% plot!
figure(24), clf

% time domain
subplot(211)
plot(time,signal,'k','linew',3)
xlabel('Time (s)')

% frequency domain
subplot(212)
plot(hz,abs(fft(signal)),'k','linew',3)
set(gca,'xlim',[0 20])
xlabel('Frequency (Hz)')
ylabel('Amplitude (a.u.)')
```

Below we have some plots of rhythmic non-sinusoidal signals. We can see that they are rhythmics because they are oscillating- aka going up and down over time, however, we see that something about them seems off- they are not smooth or curved. Additionally, they have an interesting spectral property, where there is a large spike at a lower frequency and then an integer later or so there is a smaller spike and then again another integer another spike that is smaller than the previous one. These are known as **harmonics**. Also, the y-axis says **(a.u.)**, which means **arbitrary units**- this means that this was **not normalized** so they should ignore the values and just focus on the distribution. 


| Rhythmic non-sinusoidal 1 | Rhythmic non-sinusoidal 2 | Rhythmic non-sinusoidal 3 |
|---------------------------|---------------------------|---------------------------|
| <img width="558" alt="Screenshot 2025-02-21 at 1 52 59 PM" src="https://github.com/user-attachments/assets/19da3cbc-32fa-4c51-b76a-dba520a67610" />| <img width="558" alt="Screenshot 2025-02-21 at 1 53 46 PM" src="https://github.com/user-attachments/assets/a7a3918a-ac02-4fff-9b69-8cd5a0d5d318" /> |  <img width="558" alt="Screenshot 2025-02-21 at 1 55 14 PM" src="https://github.com/user-attachments/assets/63af8b61-8cf3-482e-95aa-9b66d6ea2911" /> |

### Welch's method on phase-slip data

We start of with code that we are very familiar with by now. We create a signal- but this specific signal is interesting because it is made up of two sine waves that are essentially identical. They both have the same frequency and amplitude. However, they were concatenated in a way that it's almost like the initial sinusoidal wave skipped a beat a little bit and now it has been moved from its original phase. This actually has pretty big consequences for the fft output! The other part of the code is using Welch's method on the data. 

There are two parameters for Welch's method. The first is setting the time window (`winlen`), which represents how many time points you want in your window. The other is `skip`, which I am not sure what it means but it looks like we use this value to skip up the number of time points to then start the next time window segment (ex: we start at time point 1 for the first iteration, then skip to time point 101 for the next iteration). We then create a **Hann taper** using the `winlen` parameters, which when plotted is basically a Gaussian looking distribution. 

We then start with the **for loop**, each iteration does **not** go up by one as we are used to. Instead, the iteration goes up by the value of `skip`. This is important because essentially we will be creating a new time window at each 100 ms increment of the signal. This time window that starts 100 ms after the previous one will be `winlen` data points long, which for our data is 500 time points long. These values are then used to index the original signal and save it as `tmpdata`. This time window of the signal we are interested in is then run through regular `fft()` but we introduced the Hanns taper into the signal (multiplied them) before doing fft. The produced Fourier coefficients (is it still called that?) is then normalized and then placed into a vector (it's called matrix in the comments). This vector stores the initial normalized Fourier coefficients using the Welch's method and then after each iteration (again it goes up by the `skip` value) that new Fourier coefficients gets added into- this creating a cumulative Fourier coefficient of all the time windows used in the for loop. The `nibins` variable tells you how many time windows were produced for the signal. The signal for this example as 2000 time points, and with this signal length only 15 time windows were produced- so we can see how that will lead to poorer frequency resolution. Lastly, since the Fourier coefficient produced by this method are all added together, it would be good to then divide this sum by the total number of time windows created in the for loop!

Anyway, after going through this whole process we see that the output of Welch's method, while producing poorer frequency resolution, was better able to capture the amplitude of the sinusoid wave in the signal that was phased shift!

```
srate = 1000;
time  = (0:srate-1)/srate;

signal = [ sin(2*pi*10*time) sin(2*pi*10*time(end:-1:1)) ];

figure(25), clf
subplot(211)
plot(signal)

subplot(223)
bar(linspace(0,srate,length(signal)),2*abs(fft(signal))/length(signal))
set(gca,'xlim',[5 15])
title('Static FFT')
xlabel('Frequency (Hz)')


%% Now for Welch's method

% parameters
winlen = 500; % window length in points (same as ms if srate=1000!)
skip = 100; % also in time points;

% vector of frequencies for the small windows
hzL = linspace(0,srate/2,floor(winlen/2)+1);

% initialize time-frequency matrix
welchspect = zeros(1,length(hzL));

% Hann taper
hwin = .5*(1-cos(2*pi*(1:winlen) / (winlen-1)));


% loop over time windows
nbins = 0; % note: in the video this is nbins=1 but that's a typo.
for ti=1:skip:length(signal)-winlen
    
    % extract part of the signal
    tidx    = ti:ti+winlen-1;
    tmpdata = signal(tidx);
    
    % FFT of these data (does the taper help?)
    x = fft(hwin.*tmpdata)/winlen;
    
    % and put in matrix
    welchspect = welchspect + 2*abs(x(1:length(hzL)));
    nbins = nbins + 1;
end

% divide by nbins to complete average
welchspect = welchspect/nbins;


subplot(224)
bar(hzL,welchspect)
set(gca,'xlim',[5 15])
title('Welch''s method')
xlabel('Frequency (Hz)')
```



| FFT vs Welch for a Phase Shifted Signal |
|-----------------------------------------|
| <img width="554" alt="Screenshot 2025-02-21 at 2 22 09 PM" src="https://github.com/user-attachments/assets/2d423e55-f280-4902-a857-0f95a19933fc" /> |


### Welch's method on resting-state EEG

Warning- so in the actual video he did not multiply the Fourier coefficients from `fft()` by two and points this out. I did- so the graphs here for the power spectrum by the FFT looks larger than that in the video. 

Okay so we start by loading in the resting-state EEG data which is just one channel with 122,880 data points (`eegdata`). The sampling rate (`srate`) is 1024, which means that there are (122880/1024) 120 seconds of EEG recording (2 minutes). Anyway, we start by creating a time vector (`timevec`) and use that information to plot our signal (`eegdata`). Visually inspecting it, the time series looks like noise. When we zoom into the signal, it is very difficult to see the oscillations because there is just so much thickness and large amplitudes in the signal- probably due to **line noise**. We then take the signal, run `fft()` on it to obtain the Fourier coefficients, normalize the data properly (divide by the length of the signal and multiply the result from `abs()` by two), and then square the vector to convert the y-axis from **amplitude** to **power**.  


The next we do is use Welch's method manually. Just like above, we start with two parameters: window length (`winlength`), which is measured in time points not time and ______ (`n0verlap`). We use the value 1 as a produce of the sampling rate to define the window length to easily produce the number of time points we want for our time segment of interest- so if we wanted the number of time points for 2.4 seconds, we would multiply the sampling rate by 2.4. 

We use the information from `n0verlap` to create time points that will function as the **onset** of all time windows that will be used (`winonsets`). Lastly, we will use the code `hzW = linspace(0,srate/2,floor(winlength/2)+1);
` to set our x-axis which will correspond to the amplitude of the correct frequency. 

We then create an object that contains the **Hann window**, this is confusing because this code does differ from the code to create a **Hann window** in the previous section. 

Now we get into the good stuff, the **for loop** part. We see that the number of iterations in the loop are equal to the number of time windows we plan on using which is basically the length of the number of onset vector (`winonsets`). In this case the iteration variable (`wi`), represents the onset of when a time window starts (in time points)- thus, we can use that information to index the EEG data, with `wi` being the starting point and `wi + winlength -1` being the end point. This indexes an EEG segment that has the same number of time points as the sampling rate (`datachunk`). We then take this matrix of EEG data and multiply it by the **Hanning window** and then run `fft()` on it, normalize it, and then square it to obtain the power (`tmppow`). Since the `fft` results in a vector with redundant data, we only keep the first half using `1:length(hzW)` as an index. This information is then saved into an empty matrix (but really it is a vector since we have one channel). This process gets repeated and all the new power spectrums get summed together. 

We then do another normalization technique by dividing the sum of the power spectrums using Welch's method by the number of times this was done (number of time windows used) to create `eegpowW`. This is now finalized and can be plotted. Since we normalized the regular FFT part and the Welch's method part correctly- their plots will represent the original measurement units of microVolts. 


Lastly, we can skip the whole doing Welch's method by for loop and instead use the `pwelch()` function which is available with the 'Signal Processing Toolbox' in MATLAB. This however has some parameters that I do not fully understand well and it was no covered in depth at all in the video. Additionally, the output of this is in dB, which is another type of **normalization**, basically the units are in logarithmic scale- use with caution if you don't know what you are doing. 


```
% load data
load EEGrestingState.mat
N = length(eegdata);

% time vector
timevec = (0:N-1)/srate;

% plot the data
figure(26), clf
plot(timevec,eegdata,'k')
xlabel('Time (seconds)'), ylabel('Voltage (\muV)')

%% one big FFT (not Welch's method)

% "static" FFT over entire period, for comparison with Welch
eegpow = 2*abs( fft(eegdata)/N ).^2;
hz = linspace(0,srate/2,floor(N/2)+1);

%% "manual" Welch's method

% window length in seconds*srate
winlength = 1*srate;

% number of points of overlap
nOverlap = round(srate/2);

% NOTE about the variable nOverlap: 
% This variable actually defines the number of data 
% points to skip forwards. The true number of overlapping 
% points is winlength-nSkip. Apologies for the confusion,
% and thanks to Eleonora De Filippi for catching that mistake.


% window onset times
winonsets = 1:nOverlap:N-winlength;

% note: different-length signal needs a different-length Hz vector
hzW = linspace(0,srate/2,floor(winlength/2)+1);

% Hann window
hannw = .5 - cos(2*pi*linspace(0,1,winlength))./2;

% initialize the power matrix (windows x frequencies)
eegpowW = zeros(1,length(hzW));

% loop over frequencies
for wi=1:length(winonsets)
    
    % get a chunk of data from this time window
    datachunk = eegdata(winonsets(wi):winonsets(wi)+winlength-1);
    
    % apply Hann taper to data
    datachunk = datachunk .* hannw;
    
    % compute its power
    tmppow = 2*abs(fft(datachunk)/winlength).^2;
    
    % enter into matrix
    eegpowW = eegpowW  + tmppow(1:length(hzW));
end

% divide by N
eegpowW = eegpowW / length(winonsets);


%%% plotting
figure(27), clf, subplot(211), hold on

plot(hz,eegpow(1:length(hz)),'k','linew',2)
plot(hzW,eegpowW/10,'r','linew',2)
set(gca,'xlim',[0 40])
xlabel('Frequency (Hz)')
legend({'"Static FFT';'Welch''s method'})
title('Using FFT and Welch''s')

%% MATLAB pwelch

subplot(212)

% create Hann window
winsize = 2*srate; % 2-second window
hannw = .5 - cos(2*pi*linspace(0,1,winsize))./2;

% number of FFT points (frequency resolution)
nfft = srate*100;

pwelch(eegdata,hannw,round(winsize/4),nfft,srate);
set(gca,'xlim',[0 40])
```

| Welch's Method vs FFT + dB Welch Method (Bottom) |
|--------------------------------------------------|
| <img width="553" alt="Screenshot 2025-02-23 at 10 10 36 PM" src="https://github.com/user-attachments/assets/7efe288b-570e-49f7-a456-88ea3ccf3c9e" /> |


### Welch's Method on V1 dataset

For this section we start by loading the 'v1_laminar.mat' file that loads in eegdata (`csd`), the sampling rate (`srate`), and a time vector (`timevec`). We then change its properties from single to double and that is so we have higher precision of our data- making the next steps more meaningful. We specify that we are only interested in the channel 7 for the remaining steps (`chan2use`), then we create a **Hanns window** using `.5 - cos(2*pi*linspace(0,1,size(csd,2)))./2;`, which is basically the same code from the previous section. Lastly we use the `pwelch()` function to produce the output we want. Now using this function will produce a graph, however, since we made it equal to `[pxx,hz]`, a graph wont be produced. Instead, we create two new objects, one that contains the power spectrum from pwelch (`pxx`) and another which is a vector of corresponding frequencies (`hz`). 

We then plot this information. For the first plot we are showing the original signal. We index the eegdata (`csd`) to get all of the data from channel 7, which includes the data points across time and for all trials. We calculate the mean of that across trials and that is what gets plotted- the average response in channel 7 for all trials. 

The second plot is showing the power spectrum (unsure if it is but ChatGPT says it is). It starts by taking the matrix that saved the output from `pwelch()` named `pxx`. This is a matrix where each column represents the **power spectral density estimates** for each trial (this was obtained through the `squeeze()` function when creating it). Thus we take the mean of the elements in the second dimension, which in this case is trials, and then what we get are the average power spectral density estimates across all trials- aka these are square values that represent the square of the amplitude.  

```
clear
load v1_laminar.mat
csd = double(csd);

% specify a channel for the analyses
chan2use = 7;


% create Hann window
hannw = .5 - cos(2*pi*linspace(0,1,size(csd,2)))./2;

% Welch's method using MATLAB pwelch
[pxx,hz] = pwelch(squeeze(csd(chan2use,:,:)),hannw,round(size(csd,2)/10),1000,srate);

figure(28), clf
subplot(211)
plot(timevec, mean(csd(chan2use,:,:),3),'linew',2)
set(gca,'xlim',timevec([1 end]))
xlabel('Time (s)'), ylabel('Voltage (\muV)')

subplot(212)
plot(hz,mean(pxx,2),'linew',2)
set(gca,'xlim',[0 140])
xlabel('Frequency (Hz)')
ylabel('Power (\muV^2)')
```

| Original Signal and the Power Spectrum from `Pwelch()` |
|--------------------------------------------------------|
| <img width="553" alt="Screenshot 2025-02-23 at 10 54 18 PM" src="https://github.com/user-attachments/assets/73b2f450-d202-42b7-8ff8-c3aae0867197" /> |

I asked ChatGPT to further clarify on what the `pwelch()` function is doing and this was the response:

```
[Pxx, f] = pwelch(x, window, overlap, nfft, fs);
```

Where

- `x` -> Input signal (vector or matrix)
- `window` -> Window function applied to each segment (e.g., `hann(length)`, `hamming(length)`, or just a scalar for segment length).
- `overlap` -> Number of overlapping samples between segments (ofter 50% of the window length)
- `nfft` -> Number of FFT points (often a power of 2, like 512 or 1024)
- `fs` -> Sampling frequency (Hz) of the signal

The output of `pwelch()` depends on how `x` is defined. If `x` has units of **volts (V)**, then `Pxx` has units of **V$`^2`$/Hz**. Taking `10*log10(Pxx)` converts it to **dB/Hz**.

