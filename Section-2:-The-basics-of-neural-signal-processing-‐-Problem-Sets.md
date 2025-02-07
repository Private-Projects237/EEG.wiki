# Overview

Here we will be answering questions from a quiz at the end of section 2.


## Question 1: Create white noise

The goal of this assignment is to simulate time series data that can be used to test time-series methods. We will first start be creating some white noise.

- `EEG.srate`; we set this to 500, meaning we are collecting 500 datapoints each second. This value always represents data collected per second.
- `EEG.pnts`. Because we set `EEG.srate` as 500, we can use that to indicate how many seconds of data we want. We just multiply the `srate` by the number of seconds we are interested in. It is best to do it this way since we can continue to change `EEG.srate` but the seconds part will be left unbothered. 
- `EEG.trials`; we just set it to 30 because why not.
- `EEG.nbchan`; let's pick 10 because why not.
- `EEG.times`; there are two parts to creating a time vector. The first part is going from 0 to the total number of points (`EEG/pnts`) minus 1. That is going to give us a vector that goes from 0 to 1023 (a total of 1024 elements in the vector). Then that vector gets divided by the sampling rate (`EEG.srate`), which then converts the vector into seconds. 
- `EEG.data`; here is where we create the **white noise** and we can do that using the `randn()` function. This gives us normally distributed random numbers. We then need to make sure it is the right size, with the number of channels (`EEG.nbchan`), how long the recording is per trial (`EEG.pnts`), and how many trials there are (`EEG.trials`);
```
% specify EEG parameters
EEG.srate = 500; % sampling rate in Hz
EEG.pnts = EEG.srate*2;
EEG.trials = 30;
EEG.nbchan = 10;

% time vector
EEG.times = (0:EEG.pnts-1)/EEG.srate

% create data as white noise
EEG.data = randn(EEG.nbchan, EEG.pnts, EEG.trials);

% Plot the simulated data
plot_simEEG(EEG,2,1);
```

We see three representations of the data. We can see the signal trial data in grey and the ERP data in black. We see that these all represent random numbers. For the plot on the bottom left, we have the static power spectrum, which was done by getting the Fourier transform of the data and on the bottom right we have the time frequency plot over all of the trial. It looks like the power is increasing but really that is noise. 

**What is the effect of noise amplitude on the result graph?**
- We can do this by including a multiplicative factor in front of the rand
- `10*randn(EEG.nbchan, EEG.pnts, EEG.trials)`
- We see that increased the factor of the plot by 10 
- The plot below it increase by 100

**Do the result change if you use normally vs uniformly distributed noise?**
- `rand(EEG.nbchan, EEG.pnts, EEG.trials)` using `rand()` makes the data uniformed.
- We have a range going from 0 to 1- additionally the power spectrum is different
- However, it is actually not so different- it's just that the first value is really big
- We can confirm this using `set(gca, 'ylim', [0 .001])`

**Are the results different for different channels?**
- Technically yes but not really


| Normal | Increased Amplitude |  Uniformly Distributed | 
|--------|---------------------|------------------------|
| <img width="553" alt="Screenshot 2025-02-06 at 6 02 27 PM" src="https://github.com/user-attachments/assets/2b97ce38-b252-43ab-aadf-3c67dbcdad43" /> |  <img width="553" alt="Screenshot 2025-02-06 at 6 03 06 PM" src="https://github.com/user-attachments/assets/fb6de811-59f2-468e-b9e4-9cc43eeb6dc8" /> |  <img width="553" alt="Screenshot 2025-02-06 at 7 58 17 PM" src="https://github.com/user-attachments/assets/dc149b7f-0ff4-4a00-9a40-46e852e8f4ec" /> |   


## Question 2: Create pink noise

The goal of this exercise is to extend the previous exercise to "pink" noise. You should create the noise separately on each trial. This is noise that has decrease in power over increase in frequency.

What the code below is doing is creating a loop for each channel, and then for each channel a loop for each trial. For each trial, a power spectrum is generated and then the inverse Fourier transform is taken in order to get back into the **time domain**. We do this because pink noise is easy to define in the frequency domain. 

Let's break the code down a bit
- `s = rand(1,EEG.pnts) .* exp(-(0:EEG.pnts-1)/ed);`
- The first part of the code is creating some random numbers that are uniformly distributed. Those numbers then get multiplied by a vector that when plotted `plot(exp(-(0:EEG.pnts-1)/ed))` looks like an inverse function (called an **exponential decay function**). This multiplication results in an inverse function that has noise added to it (picture on the right)

| `plot(rand(1,EEG.pnts))` | `plot(exp(-(0:EEG.pnts-1)/ed))` | `plot(as = rand(1,EEG.pnts) .* exp(-(0:EEG.pnts-1)/ed))` |
|--------------------------|---------------------------------|----------------------------------------------------------|
<img width="553" alt="Screenshot 2025-02-06 at 8 21 21 PM" src="https://github.com/user-attachments/assets/266d63fa-a3ff-4eb6-8711-140e3a81089a" /> | <img width="553" alt="Screenshot 2025-02-06 at 8 22 06 PM" src="https://github.com/user-attachments/assets/75bfa659-6c93-40cc-850a-f89fab10492d" /> |  <img width="553" alt="Screenshot 2025-02-06 at 8 22 42 PM" src="https://github.com/user-attachments/assets/6f986fe5-f666-4331-9405-76b3824b5888" /> |

- `fc = as .* exp(1i*2*pi*rand(size(as)));`
- Here we create some Fourier coefficients- it is not too important but the phase chosen is pretty cool when plotted. These are known as **complex numbers** in the frequency domain. 

| `plot(exp(1i*2*pi*rand(size(as))))`|
|------------------------------------|
|!<img width="553" alt="Screenshot 2025-02-06 at 8 31 19 PM" src="https://github.com/user-attachments/assets/144da69d-ab0d-42df-bf07-9a788fb56f0a" /> |

- `EEG.data(chani,:,triali) = real(ifft(fc))`
- Finally, this part of the code takes the noisy inverse function multiplied by that cool ball from above and it converts it back into a signal. 

| `real(ifft(fc))`|
|------------------------------------|
|<img width="553" alt="Screenshot 2025-02-06 at 8 33 40 PM" src="https://github.com/user-attachments/assets/06b1cdf7-af1e-41ed-a517-d2d7c048b9ec" />|


```
% specify EEG parameters
EEG.srate = 500; % sampling rate in Hz
EEG.pnts = EEG.srate*2;
EEG.trials = 30;
EEG.nbchan = 4;

% the key parameter of pink noise is the exponential decay (ed)
ed = 50; % try different values

% initialize EEG data as a zeros matrix
EEG.data = zeros(EEG.nbchan, EEG.pnts, EEG.trials);

for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % generate one-sided 1/f amplitude spectrum
        as = rand(1,EEG.pnts) .* exp(-(0:EEG.pnts-1)/ed);
        
        % Fourier coefficients as amplitudes times random phases
        fc = as .* exp(1i*2*pi*rand(size(as)));
        
        % inverse Fourier transform to create the noise
        EEG.data(chani,:,triali) = real(ifft(fc));
    end
end

plot_simEEG(EEG,1,1)
```

The plot created below is really cool! Here we can see the ERPs show nothing (flat line plus nose). The power spectrum looks like 1/f (we defined it like that). The time frequency plot shows well isolated bursts of activity. If we did not know this was simulated (fake) data- this would have looked pretty interpretable. So this is a very important concept how we can get from simulated data to the final product. Thus when we look at real data, we know how to do proper statistics- so we can know if what we see arisen strictly by chance. 

|`plot_simEEG(EEG,1,1)`|
|----------------------|
| <img width="553" alt="Screenshot 2025-02-06 at 8 35 36 PM" src="https://github.com/user-attachments/assets/bad2ba06-4c51-4365-969e-93cb2838ea1b" />  |


**What looks more like real EEG data: white noise or pink noise?**
- Obviously it's pink noise. The static and dynamic power graphs look just like real EEG data. 

***Why does pink noise look more like real EEG data?*
- Because real data has that decreasing functioning line when you run a power spectrum on it

**Which values of ed make the simulated data look most like real EEG data?**
- This value represents how quickly the decay in the power spectrum occurs. It looks like having this set to 50 makes the most realistic data. 
- 'ed' has this effect because


## Question 3: Ongoing Stationary Signals

The goal here is to create a dataset with ongoing sinewaves. There should be multiple sinewaves simultaneously in each channel/trial. 

Here we are looping each channel, and in each channel we loop each trial. It looks like we are creating an empty vector to fit a sinewave. So what is the code doing?

- `sinewave = sinewave + amps(si)*sin(2*pi*frex(si)*EEG.times);`
- This part of the code is creating three separate sine waves and adding them into one complex sine wave. The value 'si' is an index and it's telling the code to create the sin waves with the parameters specified in `frex` and `amps`. Here is what the sinewaves look like summed up.

|`plot(sinewave)`|
|--------------|
|  <img width="553" alt="Screenshot 2025-02-06 at 8 54 02 PM" src="https://github.com/user-attachments/assets/d7503ddb-dd41-4432-bd29-bb40d5c7d615" /> |

- `sinewave + randn(size(sinewave))`
- However, these signals are too clean. We can add white noise to it to make it more realistic.

|`plot(sinewave + randn(size(sinewave)))`|
|----------------------------------------|
|  <img width="553" alt="Screenshot 2025-02-06 at 8 56 25 PM" src="https://github.com/user-attachments/assets/424d6e42-c795-4828-9359-7e1c59ca5b30" /> |

```
% list of frequencies and corresponding amplitudes
frex = [3 5 16]; % in Hz
amps = [3 4 5]; % in arbitrary units

% loop over channels and trials
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % create a multicomponent sine wave
        sinewave = zeros(1,EEG.pnts);
        for si=1:length(frex)
            sinewave = sinewave + amps(si)*sin(2*pi*frex(si)*EEG.times);
        end
        
        % data as a sine wave plus noise
        EEG.data(chani,:,triali) = sinewave + randn(size(sinewave));
    end
end

% and plot
plot_simEEG(EEG,1,2)
```

Now let's see when we plot the final product
- We can see the ERP looks like all of the single trials. The ERPs and single trials look the same. 
- In the static power spectrum we can see the three frequencies that we simulated (3, 5, 16 Hz)
- However, when we look at the time frequency plot, the 16 Hz looks clean but for 3 and 5 Hz we see these bursts instead of an expected line. It looks like a beat artifact and 3 Hz modulated the power at 5 Hz- this is basically a failure to recover the ground truth in the time-frequency plot. The wrong conclusion here is to say the 'static power spectrum' is better!
- There will be other cases where the time-frequency plot shows the ground truth while the 'static power spectrum' plot is the one that sucks. 

|`plot_simEEG(EEG,1,2)`|
|----------------------|
|  <img width="553" alt="Screenshot 2025-02-06 at 8 58 20 PM" src="https://github.com/user-attachments/assets/d8e87980-53b5-4b8a-92ca-ed228aed6397" /> |

**What can you chnage in the code above to make the EEG activity nonphased locked**
- We can do this by randomizing the phases!
- `sinewave = sinewave + amps(si)*sin(2*pi*frex(si)*EEG.times + rand*2*pi)`
- By handing the activity nonphased locked-we can see that the ERP information greatly decreased! The 'Static Power Spectrum' looks to to be the same. Interestingly, that beat artifact in the time-frequency plot went away.


|`amps(si)*sin(2*pi*frex(si)*EEG.times + rand*2*pi)`|
|---------------------------------------------------|
| <img width="553" alt="Screenshot 2025-02-06 at 9 06 28 PM" src="https://github.com/user-attachments/assets/8ae71c10-2e8d-4745-b4d5-c6a3f928bcc5" /> |

## Ongoing nonstationary 

We are going to create narrowband non-stationary data. This is starting to be more "realistic" (in a signal-characteristic sense) for EEG data. We are going to start in the frequency domain, introduce some noise, and then taper it by a Gaussian.

```
% signal parameters in Hz
peakfreq = 14;
fwhm     =  5;


% frequencies
hz = linspace(0,EEG.srate,EEG.pnts);

%%% create frequency-domain Gaussian
s  = fwhm*(2*pi-1)/(4*pi); % normalized width
x  = hz-peakfreq;          % shifted frequencies
fg = exp(-.5*(x/s).^2);    % gaussian


for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % Fourier coefficients of random spectrum
        fc = rand(1,EEG.pnts) .* exp(1i*2*pi*rand(1,EEG.pnts));
        
        % taper with Gaussian
        fc = fc .* fg;
        
        % go back to time domain to get EEG data
        EEG.data(chani,:,triali) = real( ifft(fc) );
    end
end

% and plot
plot_simEEG(EEG)
```
