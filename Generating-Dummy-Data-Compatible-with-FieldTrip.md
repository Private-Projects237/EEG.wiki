# Overview
This wikipage will be showcasing how we can generate our own dummy data with the same structure as the of FieldTrip. The idea is that if we generate our own dummy EEG data, that we want FieldTrip functions to apply to it, but that will only work if the same layout of the data structure is present. Thus, below we will cover exactly how to do this using mostly code provided by Grok.

Essentially, it seems that EEG data is saved within a structure that contains fields. These fields (basically variables of the EEG data structure) hold specific type of information about the recording. Most of the fields are **structured arrays**, which are basically like lists in R. This is done on purpose to keep the data very organized, but what this also means is that the elements of the structured arrays are likely **not scalar**, in most cases they are vectors or matrices. We will be exploring this further below.  


# Part 1: FieldTrip Data Structure Using ERP Data

- Below is code that we can quickly copy into MATLAB that will load in ERP data that is available online. This is actually the same dataset from [Preprocessing and event‐related potentials in EEG data](https://github.com/Private-Projects237/EEG/wiki/Preprocessing-and-event%E2%80%90related-potentials-in-EEG-data). 

```
% Restore to default pathway
clear variables 
restoredefaultpath

% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928'

% Starts FieldTrip
ft_defaults

% Set up configuration to run `ft_definetrial(cfg)`
cfg = [];
cfg.dataset             = 'oddball1_mc_downsampled_eeg.vhdr';

cfg.trialdef.eventtype  = 'STI101'; % name of trigger channel
cfg.trialdef.eventvalue = {1 2}; % 1 is standard, 2 is deviant
cfg.trialdef.prestim    = 0.200; % seconds
cfg.trialdef.poststim   = 0.600; % seconds

cfg.trialfun = 'ft_trialfun_general';

cfg = ft_definetrial(cfg); %% note that a new cfg is created here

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

- Our main interest is how the data structure looks like, which looks like the  table below. As mentioned in the introduction, the structure contains several fields (variables) which differ from each other. For example, the fields `lable`, `time`, and `trial` are all **cell arrays**. This mean that they are essentially lists, where the elements of the cell array can be scalar, a vector, or a matrix- most likely one of the last two. There are also structures present such as `hdr` and `cfg` so these fields can contain a lot more diver information nested within them. There are regular matrices saved in the fields `sampleinfo` and `trialinfo`. Lastly, there is one scalar which is the sampling rate `fsample`. 

| FieldTrip Data Structure |
|--------------------------|
| <img width="228" height="177" alt="Screenshot 2025-10-20 at 10 40 51 PM" src="https://github.com/user-attachments/assets/8c063814-b7e7-4336-8754-baff48b12643" /> |


- `hdr`: ignore for right now
- `label`: this field contains label information that represents the channels in the recording (they can be EEG or not). This information is saved as a **128 x 1 cell array**. This means that there are essentially 128 rows and each row only has one element. Each element is made up of a **string** that represents a channel name. To index this information, we can use the curly braces {} to access the string content of a specific channel. We can also use the parentheses to return a subset cell array (ex: 5 x 1  cell array). 
- `time`: This field contains 1 x 600 cell arrays. These cell arrays contain within them information about time- which is essentially **a vector**. Thus, the element of each 600 cell arrays is the same time vector (they are duplicates). We can index several vectors as one (basically subsetting the data) using the parenthesis () function or access all of the information within a vector using the curly braces {}.
- `trial`: this field contains a 1 x 600 cell arrays. These cell arrays contain within them information about channel amplitude across time for each trial. Essentially, within each of the 600 cell arrays **there is a matrix** that contains voltage information for all EEG channels in a single trial (across time). Just like for `time`, we can subset the number of cell arrays by using the parentheses () or extract the information within a matrix using the curly braces {}. 
- `fsample`: Pretty straightforward it's the sampling rate
- `sampleinfo`: This shows the sample number that the EEG data was segmented (the boundaries of the segment)
- `trialinfo`: This applies to ERP datasets where here we keep track of which segment belongs to which condition. 

| Indexing The Cell Arrays of the Data | Indexing the Matrices, Vectors, and Scalars |
|--------------------------------------|---------------------------------------------|
| <img width="403" height="668" alt="Screenshot 2025-10-20 at 11 19 14 PM" src="https://github.com/user-attachments/assets/b85122c2-a509-4a34-bd0b-3c1d10544cef" /> | <img width="381" height="357" alt="Screenshot 2025-10-20 at 11 20 41 PM" src="https://github.com/user-attachments/assets/63288912-5a18-419a-bb56-73b0f7e03f73" /> |





