# Overview
This wikipage will be following the [cleaning and processing resting-state EEG](https://www.fieldtriptoolbox.org/workshop/madrid2019/tutorial_cleaning/) guide on FieldTrip. The code is inspired closely by the pipeline published by Cheveigne & Arzounian (2018) which covers:
- Robust detrending
- Rereferencing
- Outlier detection
- Inpainting for multichannel data

Here we will do a more general pipeline with the following sequence. This should work for most rsEEG data:
1. discard pathological channels for which there is no useful signal
2. apply robust detrending to each channel
3. detect and interpolate temporally-local channel=specific glitches
4. robust reference
5. project out eye artifacts (e.g., using ICA or DSS)
6. fit and remove, or project out, 50 Hz and harmonics
7. project out alpha activity, etc.
8. apply linear analysis techniques (ICA, CSP, etc.) to further isolate activity of interest.


# Part 1: Downloading the Dataset

- The dataset used for this example is available [here](https://download.fieldtriptoolbox.org/workshop/madrid2019/tutorial_cleaning/). We then saved this data within the FieldTrip folder inside of MATLAB. This is not recommended but we did it for convenience. 

# Part 2: Starting up FieldTrip using `ft_defaults`

- We use this code to basically delete all information saved on the Workspace and start up FieldTrip functions. 

```
% Restore to default pathway
clear variables 
restoredefaultpath

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928'

% Starts FieldTrip
ft_defaults
```  

# Part 3: Reading in the Data using `ft_preprocessing()`

- Here we set up a configuration file needed to read in the EEG data plus do some minor modifications.
- `cfg.dataset`: Contains the name of the `.vdhr` file that is needed to load in the EEG data. This file contains electrode labels but is able to point to the `.vmrk` and `.eeg` files.
- `cfg.channel = 'all'`: This tells FieldTrip to read in all channels in the EEG dataset. So this can include EEG channels but also EOG or ECG channels if they are present.
- `cfg.demean = 'yes'`: This removes the mean (DC offset) from each channel's time series. Since there is no `cfg.baselinewindow` the code calculates the mean from each channel for the whole recording and centers using that mean.
- `cfg.detrend = 'no'`: We are choosing not to detrend the data, so we are not removing slow linear drifts (aka electrode drifts or sweat artifacts). 
- `reref = 'yes'`: This tells FieldTrip we want to re-reference the EEG data.
- `cfg.refchannel = 'all'`: Here we state we want to use all channels to compute the reference
- `cfg.refmethod = 'avg'`; This specified that the reference is going to be common average. Basically it takes each electrode's original signal and now subtracts it by the average signal from all electrodes. 


```
% Load in the EEG data and partially process it
subj = 'sub-22';

cfg = [];
cfg.dataset    = [subj '_task-rest_run-3_eeg.vhdr'];
cfg.channel    = 'all';
cfg.demean     = 'yes';
cfg.detrend    = 'no';
cfg.reref      = 'yes';
cfg.refchannel = 'all';
cfg.refmethod  = 'avg';
data = ft_preprocessing(cfg);
```

- The output is a structure that we have labeled as data. This structure contains 7 fields that we will be covering.
- The first field is `.hdr` (header) and it contains a pretty good overview of the EEG data. We see that the sampling rate is 250 Hz, that there are 91 channels. that there are 100,000 (samples or timepoints), which means that the recording is (100,000 / (250 * 60)) = 6.67 minutes. We can also investigate the units representing the scale of the voltage which for this recording is in micro units (uV) and that each channel is an EEG channel (stored within `.chantype`)
- We can see the names of the channels in `.label` and the `.time` field has the time points (in seconds) for the full recording (there are no trials). We can't see what the dimensions are for it but they should be the same as the number of samples in the recording (aka 100,000). Basically the time vector in a continuous recording is the same as 1:sampling number divided by the sampling rate. 
- The `.trial` field contains the raw information of the EEG. It is a single continuous trial so within it we see the dimensions of that single matrix, which represents the amplitude (in microvolts) for 91 channels across 100,000 data points. 
- We then see again what our sampling rate is with `.fsample` and `.sampleinfo` explicitly tells us we have one trial (segment) of information.

| `ft_preprocessing()` Output: Data Structure |
|---------------------------------------------|
| <img width="352" height="668" alt="Screenshot 2025-10-14 at 5 38 56 PM" src="https://github.com/user-attachments/assets/bb54956f-5358-49e1-a2d3-db0fde31703a" /> |

# Part 4: Loading Channel Coordinates using `prepare_elec_chennu2016()`

- The read in EEG dataset does not contain data information within it- so we instead used a custom

```
% Add Electrode description
data.elec = prepare_elec_chennu2016(data.label);

% Check the data structure
data
data.elec
```
- On the left we can see the non-common channel names- these correspond to **Electrical Geodesics Inc. (EGI) geodesic net** nomenclature while also having electrode names that correspond to the standard 10-10 system- thus their positioning had to be figured out using a custom function. 

- On the right we see information obtained from using this function. We now have a field labeled `.elec`, where the channel positions are present- they are made up of three values for each channel. 

| Non-Common Channel Labels | Viewing Coordinate Information |
|---------------------------|--------------------------------|
| <img width="337" height="595" alt="Screenshot 2025-10-14 at 6 03 41 PM" src="https://github.com/user-attachments/assets/1d627a36-543d-4d89-940c-ed491ec6a1d3" /> | <img width="353" height="605" alt="Screenshot 2025-10-14 at 6 04 28 PM" src="https://github.com/user-attachments/assets/cd6e1f7e-cc13-4d09-95bd-be6221028e0e" /> |

# Part 5: Manually Inspecting the EEG Data for Noise with `ft_databrowser()`

- The function below (`ft_databrowser()`) let's us visually the electrical activity for each channel in a GUI. Before we run this code there are several parameters that we specify in the configuration structure (cfg).

- `cfg.channel = 'all'`: This will show us the activity from all channels in the recording
- `cfg.layout = ft_prepare_layout([], data)`: This is telling the GUI how to order the electrodes, the visual arrangement of the channels- we set it to its default settings.
- `cfg.viewmode = 'vertical'`: This shows all the channels as one on top of each other- the channels are on the y-axis, this is in contrast to using 'buttefly' or 'component'.
- `cfg.blocksize = 5`: Represents the duration (in seconds) of the displayed time window in the GUI.
- `cfg.artifactalpha = 0.8`: Controls the transparency of the **highlighted artifacts**, aka the blinks, muscles, or channel segments that we manually create. 

A field `.artfctdef` is created that has three fields that are programmed to be empty arrays. The names of the fields are by design since they do interact with what we do within the `ft_databrowser ()` GUI. For example, any segments that get highlighted will have their boundary latencies saved within these fields respect to which type of artifact it is. This information can be used with later functions to remove them or to interpolate channels that contain noise. 

- `cfg.artfctdef.blinks.artifact = []`
- `cfg.artfctdef.badchannel.artifact = []` 
- `cfg.artfctdef.muscle.artifact = []`

```
% View the rsEEG data with `ft_databrowser()`
cfg = [];
cfg.channel       = 'all';
cfg.layout        = ft_prepare_layout([],data);
cfg.viewmode      = 'vertical';
cfg.blocksize     = 5; % time window to browse
cfg.artifactalpha = 0.8;  % this make the colors less transparent and thus more vibrant
cfg.artfctdef.blinks.artifact     = [];
cfg.artfctdef.badchannel.artifact = [];
cfg.artfctdef.muscle.artifact     = [];
artif = ft_databrowser(cfg, data);
```

- We also hard coded these segments just in case we want to replicate these results in the future
```
% Hard coding the segments made manually (to not redo it every time)
artif.artfctdef.blinks = struct('artifact', [31395 31819]);
artif.artfctdef.badchannel = struct('artifact', [11751 11937]);
artif.artfctdef.muscle = struct('artifact', [69236, 69573; 69664, 69849]);
```


- Below are segments that I highlighted that correspond to one of the three types of artifacts. I am guessing a little bit because it is hard to see and this is also a bit tricky. Regardless I picked these just so when have bad segments saved within our `artif` structure. 

| `ft_databrowser()` GUI | Bad Channel Segment |
|------------------------|---------------------|
| <img width="400" height="300" alt="Screenshot 2025-10-14 at 9 19 58 PM" src="https://github.com/user-attachments/assets/229ada43-9f6a-417e-ab79-0be261afd417" /> | <img width="400" height="300" alt="Screenshot 2025-10-14 at 9 21 00 PM" src="https://github.com/user-attachments/assets/75ba8159-549f-4f39-85f4-1b95a84e7adc" /> |

| Blink Segment | Muscle Segment |
|---------------|----------------|
| <img width="400" height="300" alt="Screenshot 2025-10-14 at 9 22 22 PM" src="https://github.com/user-attachments/assets/5d08b83c-7528-4d01-8580-282b187beb48" /> | <img width="400" height="300" alt="Screenshot 2025-10-14 at 9 23 24 PM" src="https://github.com/user-attachments/assets/f616dafd-b273-4b87-bca7-4688c259e57c" /> |


- Below we can see the latency values that correspond to boundaries for the highlighted segments using the GUI created by `ft_databrowser()`. We can see that for each artifact type we highlighted at least one segment- this will come in handy in the next steps for cleaning that require artifact. Obviously if your data does not have artifacts then the functions that follow can be skipped or else an error message will appear. 

| Artifact Segment Boundary Saved |
|---------------------------------|
| <img width="338" height="569" alt="Screenshot 2025-10-14 at 9 26 57 PM" src="https://github.com/user-attachments/assets/541b71d5-3b06-4329-8645-060faf4edf0d" /> |
 
# Part 6: Rejecting and Interpolating a Noisy Channel in its Entirety using `ft_channelrepair()`

- From the visual inspection using `ft_databrowser()`, we can create a field has the names of the electrodes that should be interpolated. Below we chose an electrode at random- we decided on 'F8', and we placed this text within '{}' when saving it. Additionally for the missing channels we left it as []. 

- We load in a custom function (.mat) file named `cfg_neighbors`. When loaded we basically have a structure with two fields. The first field is label, so it contains the names of all the channels, and the second field is 'neighnlabel' and it is a bunch of cells that contain the names of the channels that surround (neighbor) the channel of that row. 

- With that loaded, we created a configuration file (cfg) and within it we specify the bad channels, the method of interpolation, and information about the neighboring channel names- with that we can run the `ft_channelrepair()` function on the partially processed EEG data. 

```
% Hard code an electrode to interpolate
artif.badchannel  = {'F8'};
artif.misschannel = [];

% Load custom .mat file to get neighboring electrode information
load('cfg_neighbours', 'neighbours');

% Interpolate bad channels using `ft_channelrepair()`
cfg = [];
cfg.badchannel     = artif.badchannel;
cfg.method         = 'weighted';
cfg.neighbours     = neighbours;
data_fixed = ft_channelrepair(cfg,data);
```

- Below we show the contents within the neighbours structure. Notice that it says 1 x 91 struct array with fields. What this is essentially saying is that there are 91 structures, and to index a structure we need to specify that before the '.' Thus, below we index label and neighblabel information doing this.

- When we ran the `ft_channelrepai()` function, we see that it told us how many bad channels it fixed (same with missing), what the name of that channel was and the names of the neighboring channels that it used to reconstruct the signal.  

| Contents Within neighbours | `ft_channelrepair()` Output |
|----------------------------|-----------------------------|
| <img width="255" height="640" alt="Screenshot 2025-10-16 at 4 12 41 PM" src="https://github.com/user-attachments/assets/ea8fd269-2479-448e-a633-620db9742450" /> | <img width="410" height="212" alt="Screenshot 2025-10-16 at 4 49 53 PM" src="https://github.com/user-attachments/assets/b65a7104-6e53-42e8-b05c-3cbe21030fcc" /> |


# Part 7: Interpolating Bad Segments with Noisy Channel Information Using a For Loop and Several Functions

- There is quite a bit of code for this next section- so we are going to be breaking parts of it down. For starters, we decided to program two segments that we saw bad channel activity rather than one- for demonstration purposes only.

Next we can think of this section as three parts:
- **Part 1**: Extract the segments that were visually identified to have bad channels within them
- **Part 2**: Identify the bad channels within the segments and interpolate in that segment
- **Part 3**: Delete the bad segments from the original data and replace them with the interpolated channel segments
- **Part 4**: Take the original and cleaned EEG segments from part 3 and combine them into one continuous recording

With that out of the way we can now explain each part in more detail.
- **Part 1**: Essentially we are taking the EEG segments that we specified has having noisy channel activity and extracting that information by using the `ft_redefinetrial()` function. However, we want to add some padding, meaning that we want to increase the size of the segments are we are doing that by 0.1 seconds. This value gets converted into the sampling number by multiplying it by the sampling rate and then we add and subtract it from the original bad EEG segment boundary values. Additionally, anytime we add or subtract to boundaries, we run the risk of getting a value that is outside the length of the EEG recording. Thus, we also added these safety measures to change the boundary levels into 0 or the max number possible so we are always within the sampling number within the recording.
- **Part 2**: Here we take the bad EEG segments and interpolate the noisy channels one segment at a time- thus this is why we have the for loop in the code. Essentially what the code chunk is doing is identifying bad channels in the segment. What constitutes a bad channel is if it has high amplitudes present in that segment that exceed the proportion of the recording that we are comfortable with. To make it more concrete, if a channel has at least 40% (proportion threshold) of the EEG segment have really high activity (3 * the median), then that channel gets marked as bad. All channels marked as bad get interpolated using the `ft_channelrepair()` function within that segment. This is done using the information from the neighboring channels as discussed in the previous section. Additionally, if no bad channels are identified, then the most noisy channel within the recording will be interpolated. Meaning no matter what a channel will be interpolated because we flagged this segment as bad- this is done for QC purposes! After we clean all of the EEG segments we then use the `ft_appenddata()` function to basically have the EEG saved within a structure in a specific way that is compatible with other FieldTrip functions- so that part is important!
- **Part 3:** Okay so now we are going back to the original EEG dataset (the one partially cleaned) and straight up deleting the bad EEG segments using the `ft_rejectartifact()` function. Like those EEG segments are now gone- what remains is a structure that has 3 trials, basically representing the EEG data that was kept- the code did not recombine it into one segment so it remains fragmented. Because the function generates EEG segments by removing bad ones, we set a minimum to how small these EEG segments can be, the ones that remain, and if they are too small they get deleted too. We also state 'partial' because this means do not delete the full trial for having a part of it have bad EEG segments. In other words since our EEG original data is one trial, if we do not specify 'partial' it would delete the whole dataset. Lastly, we use the `ft_appenddata()` function to this time introduce the clean EEG segments into our splitted EEG data. However, all this did now was create a structure with original and clean EEG data all segmented.
- **Part 4**: This last part uses the `ft_redefinetrial()` function to take all the EEG segments and recombine the data back into one continuous recording!

```
% Modify the code to two bad channel segments
artif.artfctdef.badchannel = struct('artifact', [11751, 11937; 13698, 13902]);

%%% Part 1:
% Add some padding to bad channel segment start and end latencies
artpadding  = 0.1; % in seconds
begart      = artif.artfctdef.badchannel.artifact(:,1)-round(artpadding.*data.fsample);
endart      = artif.artfctdef.badchannel.artifact(:,2)+round(artpadding.*data.fsample);
offset      = zeros(size(endart));

% do not go before the start of the recording or the end (to correct for padding)
begart(begart<1) = 1;
endart(endart>max(data.sampleinfo(:,2))) = max(data.sampleinfo(:,2));

% Segment the bad EEG data 
cfg      = [];
cfg.trl  = [begart endart offset];
data_bad = ft_redefinetrial(cfg, data);

%%% Part 2:
% The parameters to detect artifacts are:
proportion  = 0.4; % criterion proportion of bad samples
thresh1     = 3;   % threshold in units of median absolute value over all data
data_fixed  = {};

for k=1:size(data_bad.trial, 2)
    w            = ones(size(data_bad.trial{1,k}));
    md           = median(abs(data_bad.trial{1,k}(:)));
    w(find(abs(data_bad.trial{1,k}) > thresh1*md)) = 0;
    iBad         = find(mean(1-w,2)>proportion);
    [val iBad_a] = max(max(abs(data_bad.trial{1,k}.*(1-w)),[],2));
    if isempty(iBad)
        iBad     = find(mean(1-w,2)==max(mean(1-w,2)));
        warning(['decreasing threshold to: ' num2str(max(mean(1-w,2)))]);
    end

    % we use ft_channelrepair to interpolate these short selected artifacts
    cfg = [];
    cfg.badchannel = data_bad.label([iBad;iBad_a]);
    cfg.method     = 'weighted';
    cfg.neighbours = neighbours;
    cfg.trials     = k;
    data_fixed{1,k} = ft_channelrepair(cfg, data_bad);
end

% Combine the trials into one fixed data stucture
data_fixed = ft_appenddata([], data_fixed{:});

% Remove the bad EEG segment data
clear data_bad

%%% Part 3:
% Create a configuration for deleting bad EEG segments from original data
cfg                               = [];
cfg.artfctdef.minaccepttim        = 0.010;
cfg.artfctdef.reject              = 'partial';
cfg.artfctdef.badchannel.artifact = [begart endart];
data_kept = ft_rejectartifact(cfg, data);

data = ft_appenddata([], data_kept, data_fixed);

% clear these variables from memory to avoid confusion later on
clear data_rejected data_fixed

%%% Part 4:
cfg = [];
cfg.trl = [min(data.sampleinfo(:,1)) max(data.sampleinfo(:,2)) 0];
data = ft_redefinetrial(cfg,data);
```
