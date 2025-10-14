# Overview
For this wikipage we will be going over the [Preprocessing and event-related potentials in EEG data](https://www.fieldtriptoolbox.org/workshop/oslo2019/introduction/) guide from the FieldTrip website. The goal is to cover the functions to read, clean, analyze, and visualize the MMN for one subject. Additionally, we will spend considerable time discussing what the output of cleaning functions return. 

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
