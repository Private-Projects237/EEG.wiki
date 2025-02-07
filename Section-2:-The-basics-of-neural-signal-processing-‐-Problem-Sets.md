# Overview

Here we will be answering questions from a quiz at the end of section 2.


### Question 1: Create white noise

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