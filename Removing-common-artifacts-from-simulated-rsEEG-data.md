# Overview
In this guide we will be removing artifacts that we simulated in [Generating and Visualizing Common EEG Artifacts](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Common-EEG-Artifacts). Due to this, the code to simulate the EEG data and the artifacts will not be present here but can be easily accessed in the linked guide. Additionally, we will introduce two new custom function called `ft_cleaningmetrics()` and `ft_chansegmentrepair()`.

A main takeaway from this guide is not just how to go about cleaning the EEG data, but that cleaning the data is a double edge sword. While it does reduce the effects of noise that typically increase the strength of the signal (this biases our results), cleaning the EEG data can either still leave some noise in the signal (attenuated) or remove signal with the noise- thus weakening the effect. Thus, in reality the best possible approach is to mitigate noise entirely during the recording session rather than trying to clean the data in post. 

Additionally, we create a new custom function called `ft_chansegmentrepair()` which is designed to interpolate channels within artifact segments. 

# Prologue: Introduction into the `ft_cleaningmetrics()` function
- This function only works by creating a configuration structure that contains:
    - `cfg.data_gt`: A data structure with the original simulated EEG data
    - `cfgdata_noisy`: A data structure that has the simulated EEG data with noise introduced into it
    - `cfg.data_clean`: The data structure with the denoised (or 'cleaned') version of the noisy EEG data
    - `cfg.affect_chan`: A cell array that indicates which channels (labels) noise was introduced to. Also takes in a vector of numeric values. 
    - `cfg.unaffect_chan`: A cell array of channels that were not affected (can be left empty). 

- The output of this function will produce both a printed summary table and a structure with the same information stored within it. There are essentially 6 different metrics that will report how well the data cleaning process went. These are:
1. **Pearson Correlation Coefficient**: It transforms the matrix data of both the original signal and the denoised signal into a vector and then correlated the two. This gives us an aggregate value of how correlated the datasets are to each other, with the higher the value the better. 
2. **Mean Squared Error (MSE)**: This takes the original signal that has been concatenated to be one long continuous trial and subtracts it by the cleaned signal that has also been concatenated to be one continuous trial- it is an element wise subtraction, such that the amplitude for that specific sample/channel of the signal is subtracted by the corresponding cleaned value. This essentially creates a **difference matrix of residuals** which is then squared to remove negative values and then we get the mean to produce one value. Since this is just a difference- the value of the residual is scale dependent on the original unit of measurement. Thus probably not comparable between recordings of different subjects. Also the units that this value represent are that of the original unit squared! 
3. **Normalized Root Mean Square Error (NRMSE)**: This builds off the MSE we just calculated by taking the square root of it. We do this since the original value is a squared value, so now we are converting it back into the original units of amplitude residuals. We then divide this by the **root mean squared value (RMS)** of the original signal. What does this mean? We take our original signal and square every value to removes negative amplitudes, then we take the mean of the matrix (sum up all values then divide by total number of samples aka time points * channel number)- lastly we take the square root to calculate the RMS. Essentially calculating the RMS is a way to measure the **total signal energy**. Next, by dividing the sqrt(MSE) by the RMS of the original signal, we are essentially calculating the **percentage of error still present in the cleaned dataset** after comparing it to the original signal. This error could be due to noise still present in the EEG data or even due to the cleaning technique removing away signal with the noise. 
4. **Delta (Δ) Signal-to-Noise Ratio**: This is essentially the metric that shows by how much we have improved the data by cleaning it. This is how it works- we need to remind ourselves that the noisy dataset is essentially a **summation** of original data + noise. Thus, we can do a cool trick where if we take the original dataset and subtract it by the noisy dataset (original dataset + noise) we are left with the residuals which is literally **just noise**. We can then calculate the variance of the noise and divide it from the variance of the original signal, creating a ratio where the signal is at the top (variance) and the noise is at the bottom (variance), aka a **signal-to-noise ratio**. We then transform this value by doing a log 10 transformation and multiplying it by 10, converting the ratio into a **decibel (dB)**. This unit I guess is liked because it kinda tells you how strong the numerator (signal) is compared to the denominator (noise). We essentially do this arithmetic two times- the first with the variance of the original signal and the variance of the noise and then with the variance of the original signal and the variance of the cleaned dataset (original signal + less noise), thus we would expect there to be more signal in the ratio of the later. Once they are both presented as dB, we can take their difference and this will represent by how much more signal the cleaned version was able to produce compared to the noisy dataset. 
5. **Spectral Distance**: Here we are basically getting a metric to tell us how different the average spectral properties (frequency information) from the denoised dataset is from the original. To do this we use the Welch method to convert the time information into the frequency domain for both datasets, which calculates **power** (amplitude ^2). We then take the mean of the matrices (averaging across channels and frequencies) and subtract one from the other- then take the absolute value of the difference. We then, by design, divide this difference by the **sum** of the spectral averages from both datasets- essentially what this does is produce a value of difference that is bounded between 0 and 1! So the closer the value is to 0 the better! We do this globally (a matrix with power values for all frequencies) and locally (subsetting matrix by frequency bands). 
6. **Topography Correlations**: Using the spectral information calculated in the previous step- we can calculate the correlations of power values across frequencies between corresponding channels of the original and denoised dataset. 


| Metric                  | Formula (ASCII)                                                                 |
|-------------------------|---------------------------------------------------------------------------------|
| **MSE**                 | `(1/N) * Σ (x_gt - x_est)^2`                                                    |
| **nRMSE**               | `sqrt(MSE) / RMS(x_gt)`                                                        |
| **Pearson ρ**           | `corr(x_gt, x_est)`                                                            |
| **SNR_before**          | `10 * log10( var(x_gt) / var(x_noisy - x_gt) )`                                |
| **SNR_after**           | `10 * log10( var(x_gt) / var(x_est - x_gt) )`                                  |
| **ΔSNR**                | `SNR_after - SNR_before`                                                       |
| **Spectral Distance (SD)** | `mean over f of  \|P_gt(f) - P_est(f)\| / (P_gt(f) + P_est(f) + ε)`            |
| **Band-wise SD**        | Same as SD, but averaged only over frequencies in [f_min, f_max]               |
| **Topographic Correlation** | `ρ_i = corr(x_gt(i,:), x_est(i,:))` for each channel i                         |

Where
- `x_gt`: The ground truth (original) EEG signal
- `x_est`: The denoised (estimated) EEG signal after artifact removal
- `x_noisy`: The noisy EEG data
- `N`: Number of samples across all channels and time points

Another important aspect is that these metrics are calculate three times! One for only channels that we deliberately introduced noise into, one for channels that we did not add noise to, and one for the combination of all channels. Thus this can let us know how well the denoising code worked for the noisy channels and how globally this affects the EEG recording.  


# Prologue: Introduction into the `ft_chansegmentrepair()` function
- This function is still a work in progress and in the future may work a little bit differently. Essentially, this function is taking the several code chunks from this guide: [Cleaning and processing resting-state EEG](https://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_cleaning/) and nicely packaging it into one function (plus we also augmented it a bit). It works by basically doing the following four steps:
- **Step 1**: Takes the bad EEG segments and add some padding to them (makes them slightly larger)
- **Step 2**: Run a for loop where each channel within a bad EEG segment is checked to see whether they are noisy or not by how far away their amplitude or variance is from the median. This is all decided by different thresholds that we can modify. If no channel is identified by the specified threshold, then the threshold will automatically get lowered to match the 'noisiest' channel in the segment.
- **Step 3**: Goes into the EEG dataset and deletes the bad EEG segments (in the previous steps we more like made a copy of the bad segments and then cleaned them)
- **Step 4**: Introduced the cleaned/fixed EEG segments into the original EEG dataset

To make this function work we need to specify the following configuration parameters:
- `cfg.artpadding`: number of samples added to the onset and offset latency of the bad EEG segment
- `cfg.proportion`: The proportion of the segment a channel needs to have to be considered 'noisy' and flagged as problematic
- `cfg.thresh`: An amplitude threshold that decides if a channel is noisy at a specific sample
- `cfg.mad_thresh`: Another amplitude threshold that we can use to identify flat channels (experimental)
- `cfg.neighbours`: The neighbors structure we created in the previous section
- `bad_Segments`: A matrix that contains the onset and offset samples (latencies) of the bad segment in the EEG data
- `noisy_data`: The data structure containing the noisy EEG data

Essentially this function needs this information because it is relying on `ft_channelrepair()` to interpolate the channels (more information on this in **Part 4**).


# Part 1: Removing Eye Blinks

- We can remove eye blinks by using independent component analysis (ICA). Essentially this is a type of fancy math that takes our signal and decomposes it into independent components, basically sinusoid like waves (not always but most of the time), that are made up of signal and noise. However, some components are made up of more noise than signal, and typically represent a specific type of noise. Thus, one of the components will most likely represent blink information and we can remove it. Once removed, the remaining components will be recombined to essentially recreate the EEG signal but without the blink information (I know pretty cool).


### Running ICA and Removing Blink Component
```
% Have data blinks ready
noisy_blinks = data_blinks;

% Concatinating and Obtaining EEG Rank
dat = cat(2, noisy_blinks.trial{:});
dat(isnan(dat)) = 0;
n_ic = rank(dat);

% Groppe et al. reliability estimate
size(dat,2)/(91^2)

% Running ICA
cfg = [];
cfg.method       = 'runica';
cfg.numcomponent = n_ic;
comp = ft_componentanalysis(cfg, noisy_blinks);

% Visualize the ICs produced by ICA
cfg = [];
cfg.layout        = 'EEG1005.lay';
cfg.viewmode      = 'component';
cfg.zlim          = 'maxmin';
cfg.compscale     = 'local'; % scale each component separately
cfg.continuous    = 'yes'  % Allow us to see past 2 seconds
cfg.blocksize     = 10; % seconds
cfg.contournum    = 6;
cfg.artifactalpha = 0.8;
ft_databrowser(cfg, comp);

% Hard-code rejection of Blink Component (1)
cfg = [];
cfg.component = [1]; % Components to reject
denoised_blinks = ft_rejectcomponent(cfg, comp, noisy_blinks);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_blinks); 
denoised_blinks = ft_plotchannelavg(cfg_time, denoised_blinks);
denoised_blinks = ft_plotchannelfft(cfg_fft, denoised_blinks);

% Create the topography comprehensive plot
[topo_dat, denoised_blinks] = ft_plottopoprep(denoised_blinks);
ft_plottopo(cfg_topo, topo_dat);
```

- We see that the very first component contains the blink artifacts- thus this is the component that we will be removing from the signal. Once removed we can see the direct effect that it has on the data (again to visualize the initial effect from the noise please view of the guide linked under 'Overview'). Essentially the amplitude for Fp1 and Fp2 has been decreased dramatically, representing the removal of the initial blink artifacts. However, we can see that this was also a bit of overkill as the the spectral characteristics for both channels look a little bit attenuated and now have more variability. We further confirm this with the topography maps, where in the frontal region now we have little activity- less actually than the other channels. 


| Visualizing the Independent Components | Eye Blinks Denoised Time and Frequency Domain Information |
|----------------------------------------|-----------------------------------------------------------|
| <img width="619" height="400" alt="Screenshot 2025-10-29 at 3 18 08 PM" src="https://github.com/user-attachments/assets/f6645b84-cea3-4cc8-b017-fa71e3115554" /> | <img width="1009" height="500" alt="Screenshot 2025-10-29 at 3 19 07 PM" src="https://github.com/user-attachments/assets/6042b4ab-53f8-45c6-8478-a45f3f2d5546" /> |

| Eye Blinks Denoised Topography Map |
|------------------------------------|
| <img width="1325" height="568" alt="Screenshot 2025-10-29 at 3 31 05 PM" src="https://github.com/user-attachments/assets/6088e8de-360b-4f7a-bb44-2ce210939a60" /> |



### Running the cleaning metrics code
```
% Create a structure to run `ft_cleaningmetrics()`
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_blinks;
cfg.data_clean    = denoised_blinks;
cfg.affect_chan   = {'Fp1', 'Fp2'};      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

- Here we can quantify how effective denoising the EEG data was! Based on these results- the cleaning came out pretty good. The most important metric here is the delta SNR, which we see is 7.98 for global- meaning that cleaning the data was definitely an improvement over just keeping it noisy. When it comes to how well? The global metrics look really good- but that is not surprising since they include two affected channels and 30 unaffected channels. The denoised metrics are meh, especially for the spectral distance and the topography correlation- we can see some discrepencies but this is to be expected. Overall ICA worked at denoising the data but it definitely did come at a cost to the signal!

- In my opinion a direct interpretation is that by far- cleaning the EEG data is much better than leaving it dirty. However, without a doubt the data would be so much better if the artifacts could be avoided entirely during the recording phase.

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="500" height="350" alt="Screenshot 2025-10-29 at 3 25 36 PM" src="https://github.com/user-attachments/assets/9f5d8b66-b58a-4aff-8f38-17ced424d8eb" /> |


# Part 2: Removing Eye Saccades

- Now we will be removing the eye saccades movement. There should be a disclaimer that while we are using ICA in this approach- realistically it will not work. In real data it is rare for a participant to move their eyes left or right several times (maybe like more than 10 times) in a single recording for ICA to detect it- however based on how we programmed the noise in our data, here ICA should work very well. This is because most of the noise functions we created add very similar noise to several trials in the recording AND we programmed the noise to be in more than one channel.  


### Running ICA and Removing Saccade Component
```
% Have data saccades ready
noisy_saccades = data_saccades;

% Concatinating and Obtaining EEG Rank
dat = cat(2, noisy_saccades.trial{:});
dat(isnan(dat)) = 0;
n_ic = rank(dat);

% Groppe et al. reliability estimate
size(dat,2)/(91^2)

% Running ICA
cfg = [];
cfg.method       = 'runica';
cfg.numcomponent = n_ic;
comp = ft_componentanalysis(cfg, noisy_saccades);

% Visualize the ICs produced by ICA
cfg = [];
cfg.layout        = 'EEG1005.lay';
cfg.viewmode      = 'component';
cfg.zlim          = 'maxmin';
cfg.compscale     = 'local'; % scale each component separately
cfg.continuous    = 'yes'  % Allow us to see past 2 seconds
cfg.blocksize     = 10; % seconds
cfg.contournum    = 6;
cfg.artifactalpha = 0.8;
ft_databrowser(cfg, comp);

% Hard-code rejection of Blink Component (1)
cfg = [];
cfg.component = [1]; % Components to reject
denoised_saccades = ft_rejectcomponent(cfg, comp, noisy_saccades);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_saccades); 
denoised_saccades = ft_plotchannelavg(cfg_time, denoised_saccades);
denoised_saccades = ft_plotchannelfft(cfg_fft, denoised_saccades);

% Create the topography comprehensive plot
[topo_dat, denoised_saccades] = ft_plottopoprep(denoised_saccades);
ft_plottopo(cfg_topo, topo_dat);
```

- So below we can see that the first independent component represents the weird and irregular function we used to model eye saccade movement. The biggest take away here is that the component **is irregular**, which means that ICA is essentially taking the full EEG recording and just compartmentalizing it into components that are made up of highly correlated parts of the signal. What does that mean? Well the irregular function of the eye movements was in both Fp1 and Fp2 and the reason ICA caught it was because that artifact correlated highly in two channels, thus that correlation between the channels- aka the irregular movement, is what happened to be captured and isolated by ICA to make up a component- the first component actually which explains a lot of the variance of the whole signal- this makes sense considering how impactful this type of noise is (large amplitudes). 

- We can also see that by removing the component- the channels were able to be stabilized quite a bit and that variability was introduced across trials- which is to be expected. Visualizing the the **topographical map** showed the same pattern as we saw when removing eye blinks, that not only was the noise removed but it also removed signal, which makes the activity in that channel much weaker than its neighbors. However, it also looks a lot more usable than before!
 

| Visualizing the Independent Components | Eye Saccades Denoised Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="667" height="400" alt="Screenshot 2025-10-29 at 4 03 52 PM" src="https://github.com/user-attachments/assets/1b1053fb-125d-4092-ac13-033f2aa771e1" /> | <img width="1009" height="500" alt="Screenshot 2025-10-29 at 4 05 30 PM" src="https://github.com/user-attachments/assets/524eb899-24d1-42d6-a5e0-cac23b90068e" /> |

| Eye Saccades Denoised Topography Map |
|--------------------------------------|
| <img width="1327" height="569" alt="Screenshot 2025-10-29 at 4 06 27 PM" src="https://github.com/user-attachments/assets/18e6ea23-925d-4e90-b792-08b251ac8323" /> |

```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_saccades;
cfg.data_clean    = denoised_saccades;
cfg.affect_chan   = {'Fp1', 'Fp2'};      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

- Overall in the summary table below we see that the delta SNR is pretty high indicating that cleaning the data produce a much larger signal to noise ratio. This is a very good thing. 


| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="500" height="350" alt="Screenshot 2025-10-29 at 4 07 44 PM" src="https://github.com/user-attachments/assets/e538b05a-b22f-4c1e-8757-6af4203374ef" /> |

# Part 3: Interpolating Channels

- When a channel is bad throughout the entire recording, we typically delete it and then recreate the signal using information from its neighbors (this does not need to happen consecutively), which is known as **interpolation**. To do this process we need to first do two steps:
- **Step 1**: Have our data structure contain information about the channel positions. We can do this using the `ft_read_sens()` function and specify that we are following the 10-05 system. This is a bit overkill but it is robust approach to give our electrodes positioning information- we save this information within the `.elec` field in our data.
- **Step 2:** Use the `ft_prepare_neighbours()` function to basically give us information about what the neighboring channels are to each channel in our data. Basically it is a structure filled with channel labels.
- With these two steps completed, we can create a configuration structure that contains a cell array of **bad channel labels**, the method for interpolation (we will choose 'weighted') and the neighboring channels information. With this we can use the `ft_channelrepair()` function which will **interpolate** the specified bad channels and that is it- pretty straight forward. 


```
% Have noisy channels ready
noisy_chann = data_channoise;

% Add electrode positions into the data (10-05 template)
elec_file = which('standard_1005.elc');
noisy_chann.elec = ft_read_sens(elec_file);

% Define neighbors using the standard 10-05 template
cfg = [];
cfg.method    = 'distance';        % or 'triangulation'
cfg.layout    = 'EEG1005.lay';     % Your layout file
neighbours    = ft_prepare_neighbours(cfg);

% Interpolate bad channels
cfg = [];
cfg.badchannel     = {'FC2', 'Cz', 'P7'};  % Channels to interpolate
cfg.method         = 'weighted';           % or 'average','spline', 'nearest'
cfg.neighbours     = neighbours;

% Perform interpolation
denoised_chann = ft_channelrepair(cfg, noisy_chann);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_chann); 
denoised_chann = ft_plotchannelavg(cfg_time, denoised_chann);
denoised_chann = ft_plotchannelfft(cfg_fft, denoised_chann);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, denoised_chann); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, denoised_chann);

% Create the topography comprehensive plot
[topo_dat, denoised_chann] = ft_plottopoprep(denoised_chann);
ft_plottopo(cfg_topo, topo_dat);
```

- Interpolating the bad channels had an interesting but again probably not surprising effect on the channels. They essentially do get 'fixed', meaning that their large activity (amplitudes) are decreased dramatically- and this is a by product of **interpolation**. Essentially we are recreating the signal using information from the neighboring channels- however we can't really recreate the full signal and make it look spiky kinda how the rest of the normal channels look like. Instead, we are creating a weighted mean from information of surrounding channels, which produces a more fine grained and less variable signal. 


| Visualizing the Continuous Data        | Interpolated Channels Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="642" height="400" alt="Screenshot 2025-10-29 at 6 34 43 PM" src="https://github.com/user-attachments/assets/ebecc8ab-b489-4429-b3e3-1103a4135f55" /> | <img width="1005" height="500" alt="Screenshot 2025-10-29 at 6 35 20 PM" src="https://github.com/user-attachments/assets/db9b365d-c5b6-40c7-b5d2-d4b422f5aa15" /> |

| Interpolated Channels Topography Map |
|--------------------------------------|
| <img width="1330" height="555" alt="Screenshot 2025-10-29 at 6 36 38 PM" src="https://github.com/user-attachments/assets/aa8ca6c0-9905-4d84-a796-081d4d50d133" /> |


```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_chann;
cfg.data_clean    = denoised_chann;
cfg.affect_chan   = {'FC2', 'Cz', 'P7'};      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

- As of yet I do not fully understand this but we do see that the delta to signal noise ratio is massive- indicating the interpolating the channels did dramatically denoised the EEG data. What is interesting is that its correlation to the original signal is essentially non existing. This may however not be a terrible thing and this is why. So let's say the original signal is kinda spiky but centered so that the average activity is 0. The signal oscillates a lot from - 100 to 100 (hypothetical). The interpolated signal also has a mean centered at 0 but it does not oscillate at the same rate as the original channel and its oscillation is weaker- thus when correlated it is almost like they are now orthogonal. So maybe the biggest draw back is that for higher frequencies the power will be attenuated quite a bit- but in the frequency plots we see that is a global attenuation so I am not yet sure.  


| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="384" height="266" alt="Screenshot 2025-10-29 at 6 33 09 PM" src="https://github.com/user-attachments/assets/42eb74c5-b199-4a2d-9b65-554e4469548b" /> |


# Part 4: Interpolating Channels at Specific Segments
- The code for this segment gets pretty long- and that is because there is a lot going on for a pretty simple forward technique. What makes it long is that we are doing this manually- so we need to first visually inspect the data to identify which segments have noisy channels using the `ft_databrowser()` function. Afterwards we hardcode the EEG segments so we can reproduce these results in the future. Afterwards we run our `ft_chansegmentrepair()` custom function and then demean the channels using `ft_preprocessing()`. 


### Visually Investigating The Data
```
% Have partly noisy channels ready
noisy_partchann = data_partchannoise;

% Add electrode positions into the data (10-05 template)
elec_file = which('standard_1005.elc');
noisy_partchann.elec = ft_read_sens(elec_file);

% Define neighbors using the standard 10-05 template
cfg = [];
cfg.method    = 'distance';        % or 'triangulation'
cfg.layout    = 'EEG1005.lay';     % Your layout file
neighbours    = ft_prepare_neighbours(cfg);

% View the rsEEG data with `ft_databrowser()`
cfg = [];
cfg.channel       = 'all';
cfg_view.layout = 'EEG1005.lay';
cfg.viewmode      = 'vertical';
cfg.continuous    = 'yes';  % Allow us to see past 2 seconds
cfg.blocksize     = 5; % time window to browse
cfg.artifactalpha = 0.8;  % this make the colors less transparent and thus more vibrant
cfg.artfctdef.blinks.artifact     = [];
cfg.artfctdef.badchannel.artifact = [];
cfg.artfctdef.muscle.artifact     = [];
artif = ft_databrowser(cfg, noisy_partchann);
```

- Here we manually mark the segments where there are channels with noise. The highlighted regions are just for show- however the start and starting points of the highlight segments automatically get saved within `artif.artfctdef.badchannel.artifact`. 

| Visually Mark Where the Bad Channels Are |
|------------------------------------------|
| <img width="591" height="488" alt="Screenshot 2025-10-31 at 11 34 49 AM" src="https://github.com/user-attachments/assets/466c34ea-2b06-4604-bd2f-3bd7dbfb0cd9" /> |

### Hard Code Bad Segments for Reproducibility and Clean Using `ft_chansegmentrepair()`
```
% Hard code the segments for easy replication
artif.artfctdef.badchannel.artifact = [...
        1882        4096; ...
        8966       10020; ...
       14891       18130; ...
       28979       31017; ...
       32973       35065; ...
       42427       44012; ...
       53821       56568; ...
       60906       62972; ...
       66897       68140; ...
       70973       72013; ...
       77409       78153; ...
       88893       90163; ...
       91875       92996; ...
       94992       96032; ...
       98995      100000];

% Add an offset to the bad segments
bad_segments = artif.artfctdef.badchannel.artifact;

% Set up configuration to run `ft_chansegmentrepair()`
cfg = [];
cfg.artpadding    = 0.1;
cfg.proportion    = 0.4;
cfg.thresh        = 3;
cfg.mad_thresh    = 3;
cfg.method        = 'weighted'; % for ft_channelrepair() within function
cfg.neighbours    = neighbours; % for ft_channelrepair() within function

% Run the function
denoised_partchann = ft_chansegmentrepair(cfg, bad_segments, noisy_partchann);

% Set configuration to demean channels 
cfg = [];
cfg.demean = 'yes'; % Remove DC offset
denoised_partchann = ft_preprocessing(cfg, denoised_partchann);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_partchann); 
denoised_partchann = ft_plotchannelavg(cfg_time, denoised_partchann);
denoised_partchann = ft_plotchannelfft(cfg_fft, denoised_partchann);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, denoised_partchann); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, denoised_partchann);

% Create the topography comprehensive plot
[topo_dat, denoised_partchann] = ft_plottopoprep(denoised_partchann);
ft_plottopo(cfg_topo, topo_dat);
```

- We can see essentially see regions where the channel amplitude is much more attenuated- these are the regions where channel interpolation took place just for that bad EEG segment but the channel information outside that segment was left untouched. What is great about this approach is that we see the means (black lines) for the denoised channels look very similar to that of the original signal- thus preserving a bunch of signal by not having to throw out the whole channel. 


| Visualizing the Continuous Data        | Interpolated Channels Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="784" height="400" alt="Screenshot 2025-10-31 at 5 06 30 PM" src="https://github.com/user-attachments/assets/5acec235-0c5e-47e6-8e9d-3ac1b49a13f5" /> | <img width="1011" height="500" alt="Screenshot 2025-10-31 at 5 07 10 PM" src="https://github.com/user-attachments/assets/bf58deba-b714-406a-a96e-03db4b478160" /> |

| Interpolated Channels Topography Map |
|--------------------------------------|
| <img width="1323" height="569" alt="Screenshot 2025-10-31 at 5 05 48 PM" src="https://github.com/user-attachments/assets/4bd75ae4-89df-4f34-9db9-2dc3ff5bd42d" /> |


### Denoise the data using `ft_chansegmentrepair()`
```
% Set up configuration to run `ft_chansegmentrepair()`
cfg = [];
cfg.artpadding    = 0.1;
cfg.proportion    = 0.4;
cfg.thresh        = 3;
cfg.mad_thresh    = 3;
cfg.method        = 'weighted';
cfg.neighbours    = neighbours;

% Run the function
denoised_partchann = ft_chansegmentrepair(cfg, bad_segments, noisy_partchann);

% Set configuration to demean channels 
cfg = [];
cfg.demean = 'yes'; % Remove DC offset
denoised_partchann = ft_preprocessing(cfg, denoised_partchann);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_partchann); 
denoised_partchann = ft_plotchannelavg(cfg_time, denoised_partchann);
denoised_partchann = ft_plotchannelfft(cfg_fft, denoised_partchann);
cfg_sum.datatype = 'time'; ft_plotsummarystats(cfg_sum, denoised_partchann); 
cfg_sum.datatype = 'freq'; ft_plotsummarystats(cfg_sum, denoised_partchann);

% Create the topography comprehensive plot
[topo_dat, denoised_partchann] = ft_plottopoprep(denoised_partchann);
ft_plottopo(cfg_topo, topo_dat);
```

```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_partchann;
cfg.data_clean    = denoised_partchann;
cfg.affect_chan   = {'F9', 'CP6', 'Cz'};      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

- Unsurprisingly we see that the delta signal to noise ratio is pretty high! Indicating the interpolation of the bad EEG segments with the custom function that relies on `ft_channelrepair()` worked and worked well. We also see by preserving the majority of the signal that the correlations are still pretty high instead of just 0! 


| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="384" height="272" alt="Screenshot 2025-10-31 at 2 56 52 PM" src="https://github.com/user-attachments/assets/a63f1f0e-5b20-4cb6-9b82-e4731205ccf6" /> |


# Part 5: Removing Muscle Artifacts

- Like other noise types we have simulated- the muscle artifacts in our case can be removed using ICA. However, in real data it will be very unlikely that this approach will work. Again, ICA works by taking the whole EEG data and deconstructing it into independent components that correspond to difference levels of variances. Thus for ICA to capture muscle artifacts, that same noise needs to be present multiple times throughout the whole recording, which realistically will not happen. 


```
% Have data muscles ready
noisy_muscles = data_muscle;

% Concatinating and Obtaining EEG Rank
dat = cat(2, noisy_muscles.trial{:});
dat(isnan(dat)) = 0;
n_ic = rank(dat);

% Groppe et al. reliability estimate
size(dat,2)/(91^2)

% Running ICA
cfg = [];
cfg.method       = 'runica';
cfg.numcomponent = n_ic;
comp = ft_componentanalysis(cfg, noisy_muscles);

% Visualize the ICs produced by ICA
cfg = [];
cfg.layout        = 'EEG1005.lay';
cfg.viewmode      = 'component';
cfg.zlim          = 'maxmin';
cfg.compscale     = 'local'; % scale each component separately
cfg.continuous    = 'yes'  % Allow us to see past 2 seconds
cfg.blocksize     = 10; % seconds
cfg.contournum    = 6;
cfg.artifactalpha = 0.8;
ft_databrowser(cfg, comp);

% Hard-code rejection of Blink Component (1)
cfg = [];
cfg.component = [1]; % Components to reject
denoised_muscles = ft_rejectcomponent(cfg, comp, noisy_muscles);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_muscles); 
denoised_muscles = ft_plotchannelavg(cfg_time, denoised_muscles);
denoised_muscles = ft_plotchannelfft(cfg_fft, denoised_muscles);

% Create the topography comprehensive plot
[topo_dat, denoised_muscles] = ft_plottopoprep(denoised_muscles);
ft_plottopo(cfg_topo, topo_dat);
```

- We see that for our simulated data ICA was able to capture the muscle artifact quite easily- so we go ahead and remove it when recreating the signal. As a result we see that now in the time and frequency domain that the signal information was basically corrected for. 

| Visualizing the Independent Components | Muscle Denoised Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="638" height="400" alt="Screenshot 2025-10-31 at 3 07 55 PM" src="https://github.com/user-attachments/assets/c7e51edf-63cb-4bc9-b289-54057bd5c461" /> | <img width="1003" height="500" alt="Screenshot 2025-10-31 at 3 06 43 PM" src="https://github.com/user-attachments/assets/da1d88ea-8ef1-4fd8-aa6e-ce17318516b4" /> |

| Muscle Denoised Topography Map |
|--------------------------------------|
| <img width="1326" height="562" alt="Screenshot 2025-10-31 at 3 06 07 PM" src="https://github.com/user-attachments/assets/c62d05f9-879e-4992-b3cc-6248913f496c" /> |


```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_muscles;
cfg.data_clean    = denoised_muscles;
cfg.affect_chan   = [1:12];      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

- As we can see that removing the muscle artifacts yielded a pretty large delta signal to noise ratio!

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="392" height="269" alt="Screenshot 2025-11-02 at 5 06 25 PM" src="https://github.com/user-attachments/assets/d7467613-3dc6-49d9-9f13-a099291a4f15" />|

# Part 6: Removing Line Noise

- We decided to this time only add line noise into the first 20 channels- thus allowing us to have a comparison of affected vs unaffected channels. 

```
% Have data line noise ready
noisy_linenoise = data_linenoise;

% Configure notch filter for 50 Hz
cfg = [];
cfg.demean = 'yes'; % Remove DC offset
cfg.detrend = 'yes'; % Remove linear trends
cfg.bsfilter = 'yes'; % Enable band-stop (notch) filter
cfg.bsfreq = [49 51]; % Target 50 Hz ± 1 Hz to account for slight variations
cfg.bsfiltord = 4; % Filter order (Butterworth is default for bsfilter)
denoise_linenoise = ft_preprocessing(cfg, noisy_linenoise);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoise_linenoise); 
denoise_linenoise = ft_plotchannelavg(cfg_time, denoise_linenoise);
denoise_linenoise = ft_plotchannelfft(cfg_fft, denoise_linenoise);
```

| Line Noise Removed Time and Frequency Domain Information |
|----------------------------------------------------------|
| <img width="1011" height="614" alt="Screenshot 2025-10-31 at 5 10 11 PM" src="https://github.com/user-attachments/assets/50049899-ba92-4f7b-94da-bab28cf18055" /> |

```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_linenoise;
cfg.data_clean    = denoise_linenoise;
cfg.affect_chan   = [1:20];      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="392" height="274" alt="Screenshot 2025-10-31 at 4 18 36 PM" src="https://github.com/user-attachments/assets/a1054f79-f878-4e98-9b56-09ef3cb7f6d1" /> |


# Part 7: Removing Sweat Artifacts

```
% Have data sweat ready
noisy_sweat = data_sweat;

% Create a structure to do high pass filter
cfg = [];
cfg.hpfilter = 'yes'; % Enable high-pass filter
cfg.hpfreq = 1; % Cutoff at 1 Hz to remove slow drifts
cfg.hpfiltord = 4; % Butterworth filter order
denoised_sweat = ft_preprocessing(cfg, noisy_sweat);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_sweat); 
denoised_sweat = ft_plotchannelavg(cfg_time, denoised_sweat);
denoised_sweat = ft_plotchannelfft(cfg_fft, denoised_sweat);

% Create the topography comprehensive plot
[topo_dat, denoised_sweat] = ft_plottopoprep(denoised_sweat);
ft_plottopo(cfg_topo, topo_dat);
```

| Visualizing the Continuous Data        | Sweat Denoised Time and Frequency Domain Information |
|----------------------------------------|------------------------------------------------------|
| <img width="779" height="400" alt="Screenshot 2025-10-31 at 5 16 03 PM" src="https://github.com/user-attachments/assets/288dadba-1b5d-4b81-88e9-b01cd04640ef" /> | <img width="1011" height="500" alt="Screenshot 2025-10-31 at 4 22 53 PM" src="https://github.com/user-attachments/assets/408d8dd1-b2f7-4873-8d22-e62967052acc" />  |


| Sweat Denoised Topography Map |
|--------------------------------------|
| <img width="1329" height="560" alt="Screenshot 2025-10-31 at 4 22 17 PM" src="https://github.com/user-attachments/assets/c878d212-71da-41e2-a7ad-8a36e4d61a94" /> |

```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_sweat;
cfg.data_clean    = denoised_sweat;
cfg.affect_chan   = {};      % soft-coded!
cfg.unaffect_chan = {'CP1', 'T7', 'FC6'};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="391" height="267" alt="Screenshot 2025-10-31 at 4 24 09 PM" src="https://github.com/user-attachments/assets/b7052337-7269-415a-b734-f8fa4c2e674b" /> |


# Part 8: Removing DC Offset

- Changed the dataset so that the first 20 channels have a DC offset.

```
% Have data sweat ready
noisy_drift = data_drift;

% Do a linear detrend on the data
cfg            = [];
cfg.detrend    = 'yes';
denoised_drift     = ft_preprocessing(cfg, noisy_drift);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_drift); 
denoised_drift = ft_plotchannelavg(cfg_time, denoised_drift);
denoised_drift = ft_plotchannelfft(cfg_fft, denoised_drift);
```

| Visualizing the Continuous Data | Muscle Denoised Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="784" height="400" alt="Screenshot 2025-10-31 at 4 28 24 PM" src="https://github.com/user-attachments/assets/892f58ef-9469-446c-b2fa-f10ff84680f4" />| <img width="1015" height="500" alt="Screenshot 2025-10-31 at 4 28 53 PM" src="https://github.com/user-attachments/assets/4693229a-2a47-4b48-9df5-c64a33b4e105" /> |


```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_drift;
cfg.data_clean    = denoised_drift;
cfg.affect_chan   = [1:20];      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="391" height="268" alt="Screenshot 2025-10-31 at 4 29 51 PM" src="https://github.com/user-attachments/assets/7616af2f-00a2-4c42-abea-455e7476739e" /> |


# Part 9: Removing Heart Beats

```
% Have data blinks ready
noisy_heart = data_heart;

% Concatinating and Obtaining EEG Rank
dat = cat(2, noisy_heart.trial{:});
dat(isnan(dat)) = 0;
n_ic = rank(dat);

% Groppe et al. reliability estimate
size(dat,2)/(91^2)

% Running ICA
cfg = [];
cfg.method       = 'runica';
cfg.numcomponent = n_ic;
comp = ft_componentanalysis(cfg, noisy_heart);

% Visualize the ICs produced by ICA
cfg = [];
cfg.layout        = 'EEG1005.lay';
cfg.viewmode      = 'component';
cfg.zlim          = 'maxmin';
cfg.compscale     = 'local'; % scale each component separately
cfg.continuous    = 'yes'  % Allow us to see past 2 seconds
cfg.blocksize     = 10; % seconds
cfg.contournum    = 6;
cfg.artifactalpha = 0.8;
ft_databrowser(cfg, comp);

% Hard-code rejection of Heart Component (1)
cfg = [];
cfg.component = [1]; % Components to reject
denoised_heart = ft_rejectcomponent(cfg, comp, noisy_heart);

% Plot the cleaned EEG data
figure; ft_databrowser(cfg_view, denoised_heart); 
denoised_heart = ft_plotchannelavg(cfg_time, denoised_heart);
denoised_heart = ft_plotchannelfft(cfg_fft, denoised_heart);

% Create the topography comprehensive plot
[topo_dat, denoised_heart] = ft_plottopoprep(denoised_heart);
ft_plottopo(cfg_topo, topo_dat);

```

| Visualizing the Independent Components | Heart Beat Denoised Time and Frequency Domain Information |
|----------------------------------------|-----------------------------------------------------------|
| <img width="614" height="400" alt="Screenshot 2025-10-31 at 4 48 53 PM" src="https://github.com/user-attachments/assets/2b5e8d71-8b55-46cd-9001-0ef4926dd830" /> | <img width="1012" height="500" alt="Screenshot 2025-10-31 at 4 48 07 PM" src="https://github.com/user-attachments/assets/a0a866b2-472c-4974-bea0-a7ea325e48ec" /> |


| Heart Beat Denoised Topography Map |
|------------------------------------|
| <img width="1329" height="570" alt="Screenshot 2025-10-31 at 4 47 33 PM" src="https://github.com/user-attachments/assets/0cbe9315-3441-4dfe-8a68-d2740c52e1dd" /> |

```
% Create a structure
cfg = [];
cfg.data_gt       = data;      % ground truth
cfg.data_noisy    = noisy_heart;
cfg.data_clean    = denoised_heart;
cfg.affect_chan   = [1:5, 23:28];      % soft-coded!
cfg.unaffect_chan = {};  % or leave empty

% Calculate cleaning metrics
S = ft_cleaningmetrics(cfg);
```

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="386" height="267" alt="Screenshot 2025-10-31 at 4 50 13 PM" src="https://github.com/user-attachments/assets/f890e666-0c05-459f-9454-a381a2cc7e36" /> |

