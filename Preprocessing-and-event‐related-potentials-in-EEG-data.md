# Overview
For this wikipage we will be going over the [Preprocessing and event-related potentials in EEG data](https://www.fieldtriptoolbox.org/workshop/oslo2019/introduction/) guide from the FieldTrip website. The goal is to cover the functions to read, clean, analyze, and visualize the MMN for one subject. Additionally, we will spend considerable time discussing what the output of cleaning functions return. 

The sections or parts are ordered as follows:
- Part 1: Loading the data
- Part 2: Starting FieldTrip with `ft_defaults()`
- Part 3: Visualizing the raw data with `ft_databrowser()`
- Part 4: Defining Trials for ERP Data Using `ft_definetrial()`
- Part 5: Preprocessing the ERP Data with `ft_preprocessing()`
- Part 6: Manual Trial Rejection using `ft_rejectvisual()`
- Part 7: Low-pass filtering and detrending using `ft_preprocessing()`
- Part 8: Calculating the ERPs using `ft_timelockanalysis()`
- Part 9: Plotting Single and Multiple Channels Using `ft_singleplotER()` and `ft_multiplotER()`
- Part 10: Plotting Topography using `ft_topoplotER()`
- Part 11: Taking the ERP difference (Calculating MMN) using `ft_math()` and replotting
- Part 12 (Optional): Generate a Movie of the MMN

# Part 1: Loading the data
The data is available and can be downloaded from [here](https://download.fieldtriptoolbox.org/workshop/oslo2019/). Specifically, you will want to download the following three files:
- `oddball1_mc_downsampled_eeg.eeg`
- `oddball1_mc_downsampled_eeg.vhdr`
- `oddball1_mc_downsampled_eeg.vmrk`

These files were then saved within the fieldtrip folder under `/Documents/Matlab/`. The '.eeg' file contains the matrix of EEG data, the '.vhdr' file contains information about the number of channels and the '.vmrk' contains information about the events from the recording.

# Part 2: Starting up FieldTrip with `ft_defaults()`

This part is pretty straight forward, we use the `ft_defaults()` function which allows us to use all the functions within FieldTrip.

```
% Restore to default pathway
clear variables 
restoredefaultpath

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928'

% Starts FieldTrip
ft_defaults
```

# Part 3: Visualizing the raw data with `ft_databrowser()`

- We need to give the name of the dataset we want to inspect ('oddball1_mc_downsampled_eeg.eeg') and then we stated that we want to data to be shown continuous (rather than segmented). We want the the channels to be on the y-axis so we set viewmode to 'vertically'. Lastly, we specify how much data we want to see at one time, we changed it to 2 seconds. When we run this code a GUI will appear showing us the EEG data for all the channels, we can view the data by clicking the arrows on the left side of the GUI. The arrows on the right side of the GUI control how large the voltage is for better viewing of the data. 

- We have not cleaned the data yet so what we are seeing is just the raw data as this point. 

- The 'print' part of the code is great because it saves a screenshot of the plot as a '.png'!
```
% Set up configuration to run `ft_databrowser()`
cfg            = [];
cfg.dataset    = 'oddball1_mc_downsampled_eeg.eeg';
cfg.continuous = 'yes';
cfg.viewmode   = 'vertical';
cfg.blocksize  = 1; % duration of data to display, in seconds

ft_databrowser(cfg);

set(gcf, 'units', 'normalized', 'outerposition', [0 0 1 1]) % full screen
print -dpng databrowser_oslo2019.png
```

| Viewing the Data |
|------------------|
| <img width="600" height="390" alt="Screenshot 2025-10-13 at 8 29 40 PM" src="https://github.com/user-attachments/assets/44facaa5-4a64-426a-b217-a1f50262cc52" /> |

# Part 4: Defining Trials for ERP Data Using `ft_definetrial()`

- The function below is defining the trials in the continuous EEG data. It is not **extracting or segmenting the EEG**, instead think of it more like it keeps the information within a configuration struct that will be useful later. 

- Defining the trial means that we are specifying what markers that are within the `.vmrk` file that we are interested in using for the ERP analysis. Interestingly, we are not directly loading the `.vmrk` file when running the code, but instead the `.vhdr` file that contains the label names of the channels. The reason for this is probably due to the `.vhdr` files pointing to both the `.eeg` and `.vmrk` files within it- making it convenient. We can see this under the **[Common Infos]** section. 

- To specify the trials we need to code for two parts. The first is the `.eventtype`, which is the name of the trigger channel. This is basically a specific type of trigger that is within the `.vmrk` file. In addition to this, the trigger channel has two types of trigger values, which are the values 1 and 2- we code for this in `.eventvalue`. 

- We then specify the time window for the ERPs. In `.prestim` we state how many seconds of EEG data we want to keep before the stimulus is presented and in `.postim` we state how many seconds of EEG data we want after the stimulus is presented. 

- The `.trial fun = 'ft_trialfun_general'` is the default function that takes the information we coded for to create ERPs. 

- Lastly, the `ft_definetrial()` function adds more information to our current configuration struct (cfg) by including information on the number of names of events within our data + the latency of when they occurred (within `.event` field), and the latency of the boundary of the segments (within `.trl` field).

```
% Set up configuration to run `ft_definetrial(cfg)`
cfg = [];
cfg.dataset             = 'oddball1_mc_downsampled_eeg.vhdr';

cfg.trialdef.eventtype  = 'STI101'; % name of trigger channel
cfg.trialdef.eventvalue = {1 2}; % 1 is standard, 2 is deviant
cfg.trialdef.prestim    = 0.200; % seconds
cfg.trialdef.poststim   = 0.600; % seconds

cfg.trialfun = 'ft_trialfun_general';

cfg = ft_definetrial(cfg); %% note that a new cfg is created here
```
- Below are the two file types that were mentioned. Here we see within the `.vhdr` file the information pointing to other files under **[Common Infos]**. In the `.vmrk` file we see all of the event information from the experiment. Notice that there are several types of trigger channels and event values and we only kept of the data. For example, 'Mk6' and 'Mk7' events were not saved when generating the trial information using `ft_definetrial()`. 

| `.vhdr` file | `.vmrk` file |
|--------------|--------------|
| <img width="370" height="430" alt="Screenshot 2025-10-13 at 10 39 36 PM" src="https://github.com/user-attachments/assets/6ce360c3-9c1d-4fc3-9c8f-35d98b5f2dbd" /> | <img width="370" height="422" alt="Screenshot 2025-10-13 at 10 40 03 PM" src="https://github.com/user-attachments/assets/c9127586-bf2f-48c8-bd98-f7843a7f83e0" /> | 

- On the left side we see how using `ft_definetrial()` expands our on initial configuration file (cfg). It basically adds a lot of fields to it, but the ones of the most interest are the last two, which we can partially view on the right side of the table. Within the `.event` field we see the names of the events that were saved a long with their event type (standard = 1, deviant = 2) and their original latency. The `.trl` field expands on this information by giving us the latency that makes up the segment, so it subtracts and adds to the original latency to produce latency range for each segment. 

| `ft_definetrial()` cfg | `cfg.event` and `cfg.trl` Output |
|------------------------|----------------------------------|
| <img width="465" height="686" alt="Screenshot 2025-10-13 at 10 42 25 PM" src="https://github.com/user-attachments/assets/df8e34b3-0700-4cc1-910f-1ca2998a01ec" /> | <img width="420" height="542" alt="Screenshot 2025-10-13 at 10 46 51 PM" src="https://github.com/user-attachments/assets/d1c97f6b-03bf-4258-afa8-a03ebd0f8e3c" />|

# Part 5: Preprocessing the ERP Data with `ft_preprocessing()`

- The `ft_preprocessing()` function is designed to work with the configuration output from `ft_definetrial()`, which is mentioned in the previous step. There is a lot going on here so we will make sure to explain each line thoroughly. 

- `cfg.continus = 'yes';`: This tells FieldTrip that the EEG data that it will read (it does this using information from header) is one continuous EEG recording. It then keeps the EEG segments that were mentioned within the `.trl` field.
- `cfg.hpfilter = 'no';`: This disables the high pass filter. This is because we plan on filtering the data later in the pipeline.
- `cfg.detrend = 'no';`: This disables the detrending, preventing the code from removing slow drifts. 
- `cfg.demean = 'yes';`: This is known as **baseline correction**, where the mean value is subtracted from the signal. This is essentially centering the data (voltage) within a segment.
- `cfg.baselinewindow = [-Inf 0];`: This is the segment of EEG data that it uses to calculate the mean value (the baseline), which then gets subtracted from the full signal. So essentially this happens before the demeaning. By using `-Inf` it basically goes to -200 seconds and stops at 0 to generate the mean. Another way to think about this is by saying we are **normalizing** the baseline to zero. This makes activity across trials comparable (all of their baseline means are 0 for each channel)   
- `cfg.dftfilter = 'yes';`: This is a notch filter, specifically a discrete Fourier transform (DFT)-based notch filter, which we can use to remove data from specific frequencies. So basically, this takes all the normalized EEG segments and then transforms them into the frequency domain using DFT, converts the amplitudes of specified frequencies to 0, then transforms the information back into the time domain using the inverse DFT. This selectively removes narrow-band noise without messing with the broadband EEG signals.
- `cfg.dftfreq = [50 100];`: This states the frequencies where we want the amplitude to be converted into 0 from the previous step. The 50 Hz represents typical line noise in European countries and the 100 hz it's the harmonic, which I guess is also important to remove.
- `cfg.channel = 'EEG'`: When reading in the EEG data, it will only read in the EEG channels while ignoring EOG or ECG if they are present. So this goes back to the information within the `.vdhr` file, notice all of the channels have EEG in the name- so that means they will all be read in. 
- `cfg.reref = 'yes';`: This allows the code to re-reference the EEG signals. This basically overrides how the data was originally referenced during the recording, which for this example was done using a mastoid electrode. So basically, a new signal is chosen as a reference, and then each channel has their voltage subtracted by that of the new reference, reducing common noise.
- `cfg.refchannel = 'all';`: This tells the code that for the new reference we want the signal to be an average (common average) of all the EEG channels. 
- `data = ft_preprocessing(cfg)`: Takes the information listed above and uses it to create an object that contains semi-clean EEG segments, which we will call trials. Again these trials are EEG segments created or extracted from the information in the configuration struct created by `ft_definetrial()`.

```
% Add to configuration to run `ft_preprocessing()`
cfg.continuous          = 'yes';    % data is continuous
cfg.hpfilter            = 'no';     % we do not apply a high-pass filter
cfg.detrend             = 'no';     % we do not detrend
cfg.demean              = 'yes';    % we demean (baseline correct) ...
cfg.baselinewindow      = [-Inf 0]; % using the mean activity in this window
cfg.dftfilter           = 'yes';    % a notch filter ...
cfg.dftfreq             = [50 100]; % hitting the (European) power frequency
                                    % (and its first harmonic)
cfg.channel             = 'EEG';

cfg.reref               = 'yes';    % was recorded with left mastoid but is ...
cfg.refchannel          = 'all';    % rereferenced to all (also called common average

data                    = ft_preprocessing(cfg);
```

- Below is the data structure that contains our partially cleaned ERP data. There are 8 fields within the structure which we will cover. - The first is the `.hdr` (header) field where information about the read data is kept such as the sampling rate, the number of channels, what their names are, the number of trials (there is one because it was read in continuously), the units of the amplitude (micro volts = uV) and the channel type (EEG).
- The second is the `.label` filed that contains the name of the channels read in from the `.vhdr` file. 
- The third field (`.time`) is a vector that contains the time in second compared to stimulus presentation. So it contains the time for the time before the stimulus and after the stimulus was presented, not the original time (latency) of when the trial occurred in the experiment.
- The `.trial` field is a matrix that contains the amplitude of the segment (channels x time) that corresponds to the previous field `.time`. So essentially this contains the partially cleaned EEG data that is segmented.
- `.fsample` is pretty straight forward it's the sampling rate.
- The `.sampleinfo` field represents the latency for the start and end of each trial. Basically the same information as the `.trl` event in the `ft_definetrial()` cfg output.
- And finally the last field (`.trialinfo`) tells us what type of trial the EEG segment corresponds to- so for this dataset it is either the standard (1) or the deviant (2). 

| Viewing the `data` struct part 1 | Viewing the `data` struct part 2 | 
|----------------------------------|------------------------------------|
| <img width="484" height="686" alt="Screenshot 2025-10-14 at 12 25 20 AM" src="https://github.com/user-attachments/assets/49c3f1bc-cee3-47a9-b562-e353bc9829c2" /> | <img width="484" height="608" alt="Screenshot 2025-10-14 at 12 29 09 AM" src="https://github.com/user-attachments/assets/6ddfe04e-3db3-4caa-b7d3-2aeb9f54fa7c" /> |

# Part 6: Manual Trial Rejection using `ft_rejectvisual()`

- We did some minor cleaning in the previous step, but mostly the main point of `ft_preprocessing()` preprocessing was to read in and segment the EEG data, basically creating trials. Now we can use the variance of each trial (probably by taking the variance for each trial and averaging it or something to produce a single value), and then visually see how they compare to each other. If we have cases where a few trials have variances that are pretty high compared to the rest, then they likely contain artifacts and should be removed. 

- What is interesting about this approach is that it seems effective and it's a very quick way to identify and remove bad EEG segments instead of visually inspecting all of them as a matrix. Additionally, I don't see why this could not be done automatically by using some type of threshold!

- To get this function to work we need to specify a new configuration that has an electrode layout information along with the data struct we created with `ft_preprocessing()`. 

```
% Manually reject bad trials or channels using `ft_rejetvisual()`
cfg        = [];
cfg.layout = 'natmeg_customized_eeg1005.lay';

cleaned_data_ERP = ft_rejectvisual(cfg, data);
```

- On the left we see the partially cleaned EEG data in its entirety. For example the blue box indicates that all of the EEG data is present and that nothing has been selected for removal. The metric we are using to inspect the data quality is the variance (var) but we can change it to other metrics in that list (there are many). On the bottom we see the variance for individual trials and on the right we see the variance for each channel. We can think of these two plots as marginal means! Additionally, they are interactive, so if we start to remove information from one of the marginal means it has a direct effect on the other in real time. 

- It is easiest and makes the most sense to start selecting trials that look problematic, so we do this by dragging our mouse over the trials with high variance and doing this instantly removes them. Additionally as we remove more points with high variances the plot begins to zoom in more. In addition removing the problematic trials recalculates the variances for the channels, so we see that plot has a direct effect as well from this. After removing all the bad trials we are left with the visual on the right, which looks a lot better. Pressing the button 'quit' removes the bad segments from the data and this is apparent when looking inside the 'cleaned_data_ERP' struct. 

| Before Rejection | After Rejection |
|------------------|-----------------|
| <img width="623" height="559" alt="Screenshot 2025-10-14 at 12 53 39 AM" src="https://github.com/user-attachments/assets/6ca2ff72-0160-43e8-becd-e37faa850ba4" /> | <img width="623" height="559" alt="Screenshot 2025-10-14 at 1 06 06 AM" src="https://github.com/user-attachments/assets/a972392e-7e23-4e7a-a0c3-bbc928ee90af" /> |

# Part 7: Low-pass filtering and detrending using `ft_preprocessing()`

- This is the part where we do low-pass filtering and detrend the EEG data. In most pipelines this is usually done in the very beginning, I think we saved it for last because it makes visual inspection of noisy EEG trials easier but I am not fully sure. Also, since we are modifying the EEG data, I think we need to do baseline correction again. 

- Since we are already familiar with this function we do not need to spend too much time in this section and go into the next which is calculating the ERPs.

- The output of this function again is just a data structure that we already covered in **Part 5**.

```
% Apply low-pass filter + detrending using `ft_preprocessing()`
cfg                = [];
cfg.lpfilter       = 'yes';
cfg.lpfreq         = 30;
cfg.detrend        = 'yes';     % removing linear trends
cfg.demean         = 'yes';    % we demean (baseline correct) ...
cfg.baselinewindow = [-Inf 0];  % using the mean activity in this window

data_EEG_filt = ft_preprocessing(cfg, cleaned_data_ERP);
```

# Part 8: Calculating the ERPs using `ft_timelockanalysis()`

- Below we are using the `ft_timelockanalysis()` function to generate event-related potentials. Basically what this means is that we are going to take all of the EEG segments from our fully cleaned EEG struct and then index the ones that correspond to the standard trials (1) and those to the deviant trials (2) separately. The trials from the same stimulus are essentially averaged together and that is what we mean by ERP. 

```
% Run an ERP Analysis Using `ft_timelockanalysis()`
cfg          = [];
cfg.trials   = find(data_EEG_filt.trialinfo == 1);
ERP_standard = ft_timelockanalysis(cfg, data_EEG_filt);

cfg         = [];
cfg.trials  = find(data_EEG_filt.trialinfo == 2);
ERP_deviant = ft_timelockanalysis(cfg, data_EEG_filt);
```

- Below is the ERP structure for the standard stimulus (the deviant structure is nearly identical to this). We see that there are 7 fields which we will be explaining briefly. 

- The first two fields (`.time`, `.label`) should be familiar to use, they are vectors that contain information about the time (in seconds) in relation to when stimulus presentation and the names of the channels in the recording.
- The next two fields (`.avg`, `.var`) are represent the ERP (channel x time) along with the variance (channel x time) from all the trials that were averaged together. 
- The `.dof` field informs us how many segments were averaged together to create the ERP, so this information differs between the standard and deviant ERP structures. 

| ERP Structure |
|---------------|
|<img width="465" height="693" alt="Screenshot 2025-10-14 at 1 36 51 AM" src="https://github.com/user-attachments/assets/7c1cc6a1-1adc-43ff-b8da-d2cb666e5b48" /> |


# Part 9: Plotting Single and Multiple Channels Using `ft_singleplotER()` and `ft_multiplotER()`

- This is pretty straightforward, using the data structure created from `ft_timelockanalysis()`, which creates the ERP dataset, we can now plot that information from the standard and the deviant to visually inspect them at single channels or across all channels. 

```
% Plot the ERPs using `ft_multiplotER()`
cfg        = [];
cfg.layout = 'natmeg_customized_eeg1005.lay';

figure
ft_multiplotER(cfg, ERP_standard, ERP_deviant);

print -dpng multiplot.png

% Plot the ERPs using `ft_singleplotER()`
cfg         = [];
cfg.layout  = 'natmeg_customized_eeg1005.lay';
cfg.channel = 'EEG124';
cfg.ylim    = [-5e-6 5e-6]; % Volts

figure
ft_singleplotER(cfg, ERP_standard, ERP_deviant);

hold on
xlabel('Time (s)')
ylabel('Electric Potential (V)')
plot([ERP_standard.time(1), ERP_standard.time(end)], [0 0], 'k--') % add horizontal line
plot([0 0], cfg.ylim, 'k--') % vert. l
legend({'Standard', 'Deviant'})

print -dpng singleplot.png
```
- Both plots below can be pretty informative, Starting with the single channel we can see how the standard and deviant stimuli produced a different brain activity pattern between 100 and 200 milliseconds. The plot with all the channels is actually **interactive**, so you can zoom in on any one of the channels to inspect it closer. On advantage to seeing all the channels is to detect whether or not some of them produced a noisy signal compared to the rest!


| `ft_singleplotER()` Plot | `ft_multiplotER()` plot |
|--------------------------|-------------------------|
| <img width="437" height="398" alt="Screenshot 2025-10-14 at 1 56 44 AM" src="https://github.com/user-attachments/assets/582ebdbf-e214-4dd9-a43a-f00ee6ed20fb" /> | <img width="437" height="398" alt="Screenshot 2025-10-14 at 1 57 31 AM" src="https://github.com/user-attachments/assets/5e996878-fa4b-476c-be79-9f8426a64380" /> |

# Part 10: Plotting Topography using `ft_topoplotER()`

- This is also pretty useful! While the previous plot is more focused on showing us how brain activity changes with time (after stimulus presentation) for different channels, which is basically giving us good temporal resolution, the plot below gives us more information about what is going on **spatially**.

- Essentially, we are picking a few points in time and averaging that information for each channel. We then plot what the power looks like for each channel as a heat map, so this gives us information about what is occurring in the brain across electrodes when the ERP is happening, letting us isolate the location of the potential! (Kinda it is still a bit messy). 

```
figure

cfg              = [];
cfg.layout       = 'natmeg_customized_eeg1005.lay';
cfg.xlim         = [0.100 0.170]; % seconds
cfg.zlim         = [-4e-6 4e-6]; % Volts
cfg.colorbar     = 'yes';
cfg.colorbartext =  'Electric Potential (V)';

ft_topoplotER(cfg, ERP_standard);
title('Auditory Response: Standard')
print -dpng standard_aud.png

figure
ft_topoplotER(cfg, ERP_deviant);
title('Auditory Response: Deviant')
print -dpng deviant_aud.png
```

- Below we can see topographical maps for both ERP types- this is information about brain activity, which is being compared to I think the whole signal- like when we see the color blue, which means it is negative there, this corresponds to how negative the activity is compared to the whole signal, which mirrors what we see when we look at brain activity from one channel (previous section). 
- When comparing between the two plots, we can clearly see that there is more negative activity in the deviant ERP than the standard.  

| `ft_topoplotER()` for the standard | `ft_topoplotER()` for the deviant |
|------------------------------------|-----------------------------------|
| <img width="438" height="387" alt="Screenshot 2025-10-14 at 2 05 27 AM" src="https://github.com/user-attachments/assets/922ffffe-c3e5-4339-880e-a41a19557e1d" /> | <img width="438" height="387" alt="Screenshot 2025-10-14 at 2 05 43 AM" src="https://github.com/user-attachments/assets/4e5bb8de-cd3d-4a46-9d6a-63dcf5159fa8" /> |

# Part 11: Taking the ERP difference (Calculating MMN) using `ft_math()` and replotting

- Below we use the `ft_math()` function to basically subtract the devianr ERP (x2) by the standard ERP (x1_. This is specified within the `.operation` field. The `.parameter` indicated what field from the two data structures will be used to take the difference, which is going to be 'avg' since that is where the data is stored. Basically this difference is the **MMN**.

```
% Calculate the ERP difference (MMN) using `ft_math()` 
cfg           = [];
cfg.operation = 'x2-x1';
cfg.parameter = 'avg';

difference_wave = ft_math(cfg, ERP_standard, ERP_deviant);

% Plot the ERP difference (MMN) for all channels using `ft_multiplotER()`
cfg        = [];
cfg.layout = 'natmeg_customized_eeg1005.lay';

figure
ft_multiplotER(cfg, difference_wave);

print -dpng multiplot_diff.png

% Plot the ERP difference (MMN) for a single channel using `ft_singleplotER()`
cfg         = [];
cfg.layout  = 'natmeg_customized_eeg1005.lay';
cfg.channel = 'EEG124';
cfg.ylim    = [-5e-6 5e-6]; % Volts

figure
ft_singleplotER(cfg, difference_wave);

hold on
xlabel('Time (s)')
ylabel('Difference in Electric Potential (V)')
plot([ERP_standard.time(1), ERP_standard.time(end)], [0 0], 'k--') % add horizontal line
plot([0 0], cfg.ylim, 'k--') % vert. l

print -dpng singleplot_MMN.png

% Plot the MMN Topographically for a single channel using `ft_topoplotER()`
cfg              = [];
cfg.layout       = 'natmeg_customized_eeg1005.lay';
cfg.xlim         = [0.100 0.170]; % seconds
cfg.zlim         = [-1.5e-6 1.5e-6]; % Volts
cfg.colorbar     = 'yes';
cfg.colorbartext =  'Electric Potential Difference (V)';

figure
ft_topoplotER(cfg, difference_wave);
title('Mismatch Negativity (MMN)')

print -dpng MMN.png
```

| MMN for a single channel | MMN for all channels | MMN topography |
|--------------------------|----------------------|----------------|
| <img width="438" height="290" alt="Screenshot 2025-10-14 at 2 25 55 AM" src="https://github.com/user-attachments/assets/3e6be398-1dad-49da-a4f4-6376fad90bdb" /> | <img width="438" height="290" alt="Screenshot 2025-10-14 at 2 26 50 AM" src="https://github.com/user-attachments/assets/1415ef56-66e9-406d-9e7a-c094287ab934" /> | <img width="438" height="290" alt="Screenshot 2025-10-14 at 2 27 07 AM" src="https://github.com/user-attachments/assets/fccd5a95-f373-4043-982b-c42e14215fc6" /> |


# Part 12 (Optional): Generate a Movie of the MMN

```
% Generate a movie using `ft_movieplotER()`
figure

cfg        = [];
cfg.layout = 'natmeg_customized_eeg1005.lay';

ft_movieplotER(cfg, difference_wave);
```
