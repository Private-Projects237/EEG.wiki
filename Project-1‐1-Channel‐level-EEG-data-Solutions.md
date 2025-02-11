# Overview 

Here we will be going over the code that was used to create different types of simulated data.

## Part 1: Creating a pure phase-locked sine wave

The code below needs 5 parameters for it to work: sampling rate (`EEG.srate`), time points (`EEG.pnts`), number of trials (`EEG.trials`), the number of channels (`EEG.nbchan`), and the frequency of the sine wave (`sinefreq`). Notice most of these variables share the 'EEG' in the beginning portion, meaning a structure is being created called EEG that contains the different fields we need- except these values are essentially fixed since there is only one type of value for each variable. A time vector can then be created from the number of time points and the sampling rate- creating a vector starting at 0 that increases by the 2 milliseconds (1/srate). 

Afterwards the `EEG.data` variable is created by creating a sine wave that is the same length as the time points for the EEG for each trial and each channel. This sine wave uses the same parameters each time (ex: the frequency), thus each sine wave is identical. Therefore, the final `EEG.data` is just comprised of identical sine waves for each channel. 

```
%% 1) pure phase-locked sine wave

% parameters
EEG.srate  = 500; % sampling rate in Hz
EEG.pnts   = 1500;
EEG.trials = 30;
EEG.nbchan = 23;

sinefreq = 6.75; % in Hz

% time vector
EEG.times = (0:EEG.pnts-1)/EEG.srate;


% loop over channels and create data
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        % data as a sine wave
        EEG.data(chani,:,triali) = sin(2*pi*sinefreq*EEG.times);
    end
end

% the function below takes at least one argument (EEG),
% and optionally a second argument (channel number),
% and optionally a third argument (figure number)
plot_simEEG(EEG,1,1)
plot_simEEG(EEG,5,2)
plot_simEEG(EEG,10,3)
```

| Plotting first channel | Plotting fifth channel | Plotting tenth channel|
|------------------------|------------------------|-----------------------|
|  <img width="553" alt="Screenshot 2025-02-10 at 4 17 15 PM" src="https://github.com/user-attachments/assets/edc3a286-329c-4097-b982-fdb0eb38bcb4" /> |  <img width="553" alt="Screenshot 2025-02-10 at 4 17 45 PM" src="https://github.com/user-attachments/assets/5807b371-fbc4-456f-9ad7-b2a3b12cf969" />  |  <img width="553" alt="Screenshot 2025-02-10 at 4 18 10 PM" src="https://github.com/user-attachments/assets/30a98736-aa4c-4008-bec1-bcc717ab9082" /> |

Notice above the `plot_simEEG()` function produces essentially the same information for the three channels. We can see in the top graph the number of oscillation of the sine wave over time- which represents the frequency. The bottom left graph shows the power spectrum which represents the frequency used in the data. Lastly the time-frequency plot represents the same data as the static power spectrum.


## Part 2: Creating non-phase locked sine waves

Now we will be creating **non-phase locked** sine waves. This means that when we create a sine wave using the code from above, we will now shift it randomly for each trial. Thus, when we compute an ERP for several sine waves (all have the same amplitude and frequency) it will be smaller or attenuated than if the trials were phase-locked. This is because amplitudes from some trials may cancel out if they are not overlapping with each other 100%. 

```
%% 2) pure non-phase-locked sine wave

% hint: copy/paste the code above but add something inside the sine 
%       function on each trial.

% loop over channels and create data
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        % data as a sine wave
        EEG.data(chani,:,triali) = sin(2*pi*sinefreq*EEG.times + 2*pi*rand);
    end
end

% the function below takes at least one argument (EEG),
% and optionally a second argument (channel number),
% and optionally a third argument (figure number)
plot_simEEG(EEG,1,1)
```
| Plotting first channel | Plotting first channel again |
|------------------------|------------------------------|
| <img width="550" alt="Screenshot 2025-02-10 at 4 28 14 PM" src="https://github.com/user-attachments/assets/cd820ea8-ea8b-488f-9b00-4ea654652eb5" /> | <img width="550" alt="Screenshot 2025-02-10 at 4 29 01 PM" src="https://github.com/user-attachments/assets/0e003229-41d0-4baf-a34c-006c2aefd94c" /> |

When comparing the two plots above, notice their amplitudes of the ERP are different. This is due strictly to random variation in the phase shift and nothing more. Also, notice that the information from the other two graphs are essentially identical!


## Part 3: Creating phase locked multi sine waves


Now we will be including additional values to a frequency variable (`frex`) and an amplitude variable (`amps`). This will help us create complex sine waves or multi sine waves, which are essentially sine waves made up of different simple sine waves (one fixed frequency and one fixed amplitude). There is no random variable introduce into the code thus data in all channels will be identical. 

```
% list of frequencies and corresponding amplitudes
frex = [ 3 5 16 ];
amps = [ 2 4 5  ];


% loop over channels and trials
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % hint: copy code from video "Three important equations..."
        sinewave = zeros(1,EEG.pnts);
        for si=1:numel(frex)
            sinewave = sinewave + amps(si)*sin(2*pi*frex(si)*EEG.times);
        end
        
        
        % data as a sine wave
        EEG.data(chani,:,triali) = sinewave;
    end
end

plot_simEEG(EEG,1,1)
plot_simEEG(EEG,5,2)
plot_simEEG(EEG,10,3)
```

| Plotting first channel | Plotting fifth channel | Plotting tenth channel|
|------------------------|------------------------|-----------------------|
| <img width="550" alt="Screenshot 2025-02-10 at 5 11 30 PM" src="https://github.com/user-attachments/assets/bcd1ca87-6c2d-4d9c-8242-65cc425fbf57" /> | <img width="550" alt="Screenshot 2025-02-10 at 5 12 06 PM" src="https://github.com/user-attachments/assets/2da3078a-a41f-438d-a0c2-030ce5a475ba" />  |  <img width="550" alt="Screenshot 2025-02-10 at 5 12 31 PM" src="https://github.com/user-attachments/assets/75ede60d-3609-4c8c-b45d-b3d0831c4139" /> |

From these graphs, we can see that the information from each channel is identical (again to be expected since there is no random function introduced into creating the sine waves). The ERP channel looks complex as it goes up and down but has several spikes in it- representing the different frequencies that comprise the signal. In the bottom left graph we can see the frequencies and the amplitudes of those frequencies that make up the complex sine wave. Additionally we can kinda also see this information in the time-frequency plot, but it's a little messy to understand in the lower frequency part.


## Part 4: Creating nonstationary sine waves

The code here is pretty complex- I don't think it is that insightful to explain it but rather just show it along with its output.

```
%% 4) nonstationary sine waves

% loop over channels and trials
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % hint: instantaneous frequency via interpolated random numbers
        freqmod = 20*interp1(rand(1,10),linspace(1,10,EEG.pnts));
        signal  = sin( 2*pi * ((EEG.times + cumsum(freqmod))/EEG.srate) );

        EEG.data(chani,:,triali) = signal;
    end
end

plot_simEEG(EEG,2,4)
```
| Nonstationary sine wave |
|-------------------------|
| <img width="550" alt="Screenshot 2025-02-10 at 6 41 41 PM" src="https://github.com/user-attachments/assets/378abe8c-6664-4508-8a65-6a7077a594be" /> |

This is starting to look more physiological interpretable. The data looks more like what you would expect from real data. No more explanation is given for this.


## Part 5: Creating transient oscillations w/Gaussian

This code requires three parameters in order to create the transient oscillations. They are the peaktime, the width of the Gaussian distribution, and the frequency of the wave. With these parameters we can create a Gaussian taper, which is just a Gaussian (normal be curve) distribution. 

Once that is done, we can create sine waves this time with a bit of a different approach but it produces sinusoid waves nonetheless. Once this sinusoid wave gets multiplied by the Gaussian distribution, it then creates that cool plot where we see up and downs quickly increase and decreasing in amplitude over a small section of time. 

```

% Gaussian and sine parameters
peaktime = 1; % seconds
width    = .12;
sinefreq = 7; % for sine wave

% create Gaussian taper
gaus = exp( -(EEG.times-peaktime).^2 / (2*width^2) );


% loop over channels and trials
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % trial-unique sine wave
        cosw = cos(2*pi*sinefreq*EEG.times);
        
        EEG.data(chani,:,triali) = cosw .* gaus;
    end
end

plot_simEEG(EEG,2,5)
```

| Transient Oscillation w/ Gaussian |
|-----------------------------------|
| <img width="550" alt="Screenshot 2025-02-10 at 6 48 06 PM" src="https://github.com/user-attachments/assets/0ed0e7f7-cb40-455c-b96b-c5102947a4dd" /> |

We don't see single trials in the image (grey), because they are all identical, so they are all plotted behind the black ERP signal (aka zero variability because no random function is introduced). Here is a case where the Time-Frequency plot gives us a better depiction of what is happening in the data rather than a static power spectrum. This is because the Time-Frequency plot can show us that the activity is brief while the Static power spectrum does not!


**What if this was not phased locked??**

Below we modified the code from above by introducing a `+ 2*pi*rand` into the line of code that creates the sinusoid wave. This causes the transient oscillation in each trial to slightly shift randomly. The end result is that we can see differences in the single trials (grey) and that these differences (variation) weakens the ERP. 

```
% Gaussian and sine parameters
peaktime = 1; % seconds
width    = .12;
sinefreq = 7; % for sine wave

% create Gaussian taper
gaus = exp( -(EEG.times-peaktime).^2 / (2*width^2) );


% loop over channels and trials
for chani=1:EEG.nbchan
    for triali=1:EEG.trials
        
        % trial-unique sine wave
        cosw = cos(2*pi*sinefreq*EEG.times + 2*pi*rand);
        
        EEG.data(chani,:,triali) = cosw .* gaus;
    end
end

plot_simEEG(EEG,2,5)
```

| Transient Oscillation w/ Gaussian not Phased-Locked |
|-----------------------------------------------------|
|  <img width="550" alt="Screenshot 2025-02-10 at 6 55 08 PM" src="https://github.com/user-attachments/assets/e009ae35-2f69-402f-a5e2-7f7b468b46c0" />  |
