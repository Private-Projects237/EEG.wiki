# Overview
In this guide we will be removing artifacts that we simulated in [Generating and Visualizing Common EEG Artifacts](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Common-EEG-Artifacts). Due to this, the code to simulate the EEG data and the artifact will not be present here but can be easily accessed in the linked guide. Additionally, we will introduce a new custom function called `ft_cleaningmetrics()`.

A main takeaway from this guide is not just how to go about cleaning the EEG data, but that cleaning the data is a double edge sword. While it does reduce the effects noise that typically increase the strength of the signal (this biases our results), cleaning the EEG data can either still leave some noise in the signal (attenuated) or remove signal with the noise- thus weakening the effect. Thus, in reality the best possible approach is to mitigate noise entirely during the recording session rather than trying to clean the data in post. 

# Prologue: Introduction into the `ft_cleaningmetrics()` function
- This function only works by creating a configuration structure that contains:
    - `cfg.data_gt`: A data structure with the original simulated EEG data
    - `cfgdata_noisy`: A data structure that has the simulated EEG data with noise introduced into it
    - `cfg.data_clean`: The data structure with the denoised (or 'cleaned') version of the noisy EEG data
    - `cfg.affect_chan`: A cell array that indicates which channels noise was introduced to

- The output of this function will produce both a printed summary table and a structure with the same information stored within it. There are essentially 6 different metrics that will report how well the data cleaning process went. These are:
1. **Pearson Correlation Coefficient**: It transforms the matrix data of both the original signal and the denoised signal into a vector and then correlated the two. This gives us an aggregate value of how correlated the datasets are to each other, with the higher the value the better. 
2. **Mean Squared Error (MSE)**: This takes the original signal that has been concatenated to be one long continuous trial and subtracts it by the cleaned signal that has also been concatenated to be one continuous trial- it is an element wise subtraction, such that the amplitude for that specific sample/channel of the signal is subtracted by the corresponding cleaned value. This essentially creates a **difference matrix of residuals** which is then squared to remove negative values and then we get the mean to produce one value. Since this is just a difference- the value of the residual is scale dependent on the original unit of measurement. Thus probably not comparable between recordings of different subjects. Also the units that this value represent are that of the original unit squared! 
3. **Normalized Root Mean Square Error (NRMSE)**: This builds off the MSE we just calculated by taking the square root of it. We do this since the original value is a squared value, so now we are converting it back into the original units of amplitude residuals. We then divide this by the **root mean squared value (RMS)** of the original signal. What does this mean? We take our original signal and square every value to removes negative amplitudes, then we take the mean of the matrix (sum up all values then divide by total number of samples aka time points * channel number)- lastly we take the square root to calculate the RMS. Essentially calculating the RMS is a way to measure the **total signal energy**. Next, by dividing the sqrt(MSE) by the RMS of the original signal, we are essentially calculating the **percentage of error still present in the cleaned dataset** after comparing it to the original signal. This error could be due to noise still present in the EEG data or even due to the cleaning technique removing away signal with the noise. 
4. **Signal-to-Noise Ratio Delta Δ**: This is essentially the metric that shows by how much we have improved the data by cleaning it. This is how it works- we need to remind ourselves that the noisy dataset is essentially a **summation** of original data + noise. Thus, we can do a cool trick where if we take the original dataset and subtract it by the noisy dataset (original dataset + noise) we are left with the residuals which is literally **just noise**. We can then calculate the variance of the noise and divide it from the variance of the original signal, creating a ratio where the signal is at the top (variance) and the noise is at the bottom (variance), aka a **signal-to_noise ratio**. We then transform this value by doing a log 10 transformation and multiplying it by 10, converting the ratio into a **decibel (dB)**. This unit I guess is liked because it kinda tells you how strong the numerator (signal) is compared to the denominator (noise). We essentially do this arithmetic two times- the first with the variance of the original signal and the variance of the noise and then with the variance of the original signal and the variance of the cleaned dataset (original signal + less noise), thus we would expect there to be more signal in the ratio of the later. Once they are both presented as dB, we can take their difference and this will represent by how much more signal the cleaned version was able to produce compared to the noisy dataset. 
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

# Part 1: Removing Eye Blinks

- We can remove eye blinks by using independent component analysis (ICA). Essentially this is a type of fancy math that takes our signal and decomposes it into independent components, basically sinusoid like waves, that are made up of signal and noise. However, some components are made up of more noise than signal, and typically represent a specific type of noise. Thus, one of the components will most likely represent blink information and we can remove it. Once removed, the remaining components will be recombined to essentially recreate the EEG signal but without the blink information (I know pretty cool).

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

- We see that the very first component contains the blink artifacts- thus this is the component that we will be removing from the signal. Once removed we can see the direct effect that it has on the data (again to visualize the initial effect from the noise please view of the guide linked under 'Overview'). Essentially the amplitude for Fp1 and Fp2 has been decreased dramatically, essentially removing the initial blink artifacts. However, we can see that this was also a but of overkill as the the spectral characteristics for both channels look a little bit attenuated and now have more variability. We further confirm this with the topography maps, where in the frontal region now we have little activity- less actually than the other channels. 


| Visualizing the Independent Components | Eye Blinks Denoised Time and Frequency Domain Information |
|----------------------------------------|-----------------------------------------------------------|
| <img width="619" height="509" alt="Screenshot 2025-10-29 at 3 18 08 PM" src="https://github.com/user-attachments/assets/f6645b84-cea3-4cc8-b017-fa71e3115554" /> | <img width="1009" height="616" alt="Screenshot 2025-10-29 at 3 19 07 PM" src="https://github.com/user-attachments/assets/6042b4ab-53f8-45c6-8478-a45f3f2d5546" /> |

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

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="500" height="350" alt="Screenshot 2025-10-29 at 3 25 36 PM" src="https://github.com/user-attachments/assets/9f5d8b66-b58a-4aff-8f38-17ced424d8eb" /> |


# Part 2: Removing Eye Saccades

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

| Visualizing the Independent Components | Eye Saccades Denoised Time and Frequency Domain Information |
|----------------------------------------|-------------------------------------------------------------|
| <img width="667" height="548" alt="Screenshot 2025-10-29 at 4 03 52 PM" src="https://github.com/user-attachments/assets/1b1053fb-125d-4092-ac13-033f2aa771e1" /> | <img width="1009" height="618" alt="Screenshot 2025-10-29 at 4 05 30 PM" src="https://github.com/user-attachments/assets/524eb899-24d1-42d6-a5e0-cac23b90068e" /> |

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

| Cleaning Metrics Summary Table |
|--------------------------------|
| <img width="500" height="350" alt="Screenshot 2025-10-29 at 4 07 44 PM" src="https://github.com/user-attachments/assets/e538b05a-b22f-4c1e-8757-6af4203374ef" /> |

# Part 3: Interpolating Channels




