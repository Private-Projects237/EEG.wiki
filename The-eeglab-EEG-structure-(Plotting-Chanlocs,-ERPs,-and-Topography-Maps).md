# Overview

We will be using dummy data to get a field for the eeglab EEG structure.


```
% This code works when your working directory is inside section 3 of the Udemy course

% EEG sample data
load sampleEEGdata

% explore a bit..
EEG

%% plot ERPs

% compute the ERP on each channel
erp = mean(EEG.data,3);


% pick a channel and plot ERP
chan2plot = 'fcz';

figure(1), clf
plot(EEG.times,erp( strcmpi({EEG.chanlocs.labels},chan2plot) ,:),'linew',2)

%% plot topographical maps

time2plot = 300; % in ms

% convert time in ms to time in indices
[~,tidx] = min(abs(EEG.times-time2plot));

figure(2), clf
topoplotIndie(erp(:,tidx),EEG.chanlocs);
```

| EEG Structure|
|--------------|
| <img width="876" alt="Screenshot 2025-02-10 at 3 06 47 PM" src="https://github.com/user-attachments/assets/f2addb2c-b037-4364-a218-0dea52488d53" /> |

Typing 'EEG' into the command window produces the EEG structure shown above. Many of them are set to empty- meaning we do not need them.
- `nbchan`: the number of channels in the dataset
- `trials`: the number of trials
- `pnts`: the number of time points
- `xmin`: First time point in seconds
- `xmax`: The last time point in seconds
- `times`: A vector of time points, should match the value from `pnts` (functions as x-axis in plots)
- `data`: where all the data are contained (3 dimensional matrix, which corresponds to the number of channels, time points, and trials.)
- `chanlocs`: contains all of the channel locations
- `epoch`: A structure that corresponds to the trial

### `EEG.chanlocs`

| `EEG.chanlocs`| `EEG.chanlocs(39)`|
|---------------|-------------------|
| <img width="281" alt="Screenshot 2025-02-10 at 3 10 56 PM" src="https://github.com/user-attachments/assets/eedd1c73-5cce-42de-bac6-1bea547aaed4" /> | <img width="281" alt="Screenshot 2025-02-10 at 3 12 45 PM" src="https://github.com/user-attachments/assets/628e2cf7-690f-431b-b57e-cc1286f4a3a0" /> |
 
Typing in 'EEG.chanlocs' produces a structure with fields indicating channel locations. We can look at one of these, for example `EEG.chanlocs(39)`. So by specifying an element in the structure we can see all their data for it- it's almost as we are indexing a dataframe in R by a row number. 

We can also visualize this information by plotting all values of X against the values of Y in this structure.

```
plot([EEG.chanlocs.X], [EEG.chanlocs.Y], 's')
axis square

% Plot channels in 3D
plot3([EEG.chanlocs.X], [EEG.chanlocs.Y], [EEG.chanlocs.Z],'s')
axis square
```

| Plotting Chanlocs | Plotting Channels in 3D |
|-------------------|-------------------------|
| <img width="554" alt="Screenshot 2025-02-10 at 3 16 56 PM" src="https://github.com/user-attachments/assets/748e3812-4f38-49fd-a6b7-7612ad713bac" /> | <img width="554" alt="Screenshot 2025-02-10 at 3 18 19 PM" src="https://github.com/user-attachments/assets/92471aee-f847-4e9b-8b69-fda9e0c32650" /> |

### `EEG.epoch`

| `EEG.epoch`| `EEG.epoch(40)`|
|------------|----------------|
|  <img width="283" alt="Screenshot 2025-02-10 at 3 20 25 PM" src="https://github.com/user-attachments/assets/1ecfe6fe-f17a-4440-b41b-843f90934187" /> |  <img width="414" alt="Screenshot 2025-02-10 at 3 31 57 PM" src="https://github.com/user-attachments/assets/6f58c5ca-f20e-4bb6-b6f5-e2b14aa5cd88" /> |

This is also a structure that produces several fields. We can also isolate a specific epoch, for example `EEG.epoch(40)`. From all the fields present the ones we really care about are 'eventlatency' and 'eventtype'. The 'eventlatency' corresponds to the timing of events in the experiment in milliseconds. Each latency corresponds to an event which is mentioned in 'eventtype'. Thus, both information together tell you what stimuli were presented in a trial, in what order and frequency, and in what latency. 

### Computing event-related potentials (ERPs)

This is the average over all the trials at each time point. Thus we can calculate the ERP by taking the mean of the data at the third dimension (trials). Essentially, you can think of channels x time points to equal all data representing one trial, we now take each trial and average into one trial, which produces the ERP. We can do this with the code below. Now we have the average activity of trials for each channel and time point. 

```
erp = mean(EEG.data, 3);
```

We can then plot the erp for one of the channels using this code.

```
% pick a channel and plot ERP
chan2plot = 'fcz';

figure(1), clf
plot(EEG.times,erp( strcmpi({EEG.chanlocs.labels},chan2plot) ,:),'linew',2)
```

| ERP of FCz |
|------------|
|  <img width="553" alt="Screenshot 2025-02-10 at 3 39 24 PM" src="https://github.com/user-attachments/assets/3c4d7b95-9ee1-4fdc-9486-0646230ba9b5" />  |

Above we can see the average potential or the **phased-locked** part of the signal average over all the trials. 


### Plotting Topography

This plots activity from all channels at a specific time point- so this is another way of visualizing data, except spatially in one point in time. We can use a custom made function to do this. 

```
time2plot = 300; % in ms

% convert time in ms to time in indices
[~,tidx] = min(abs(EEG.times-time2plot));

figure(2), clf
topoplotIndie(erp(:,tidx),EEG.chanlocs);

```

| Topographical Map at 300 ms|
|----------------------------|
| <img width="553" alt="Screenshot 2025-02-10 at 3 46 35 PM" src="https://github.com/user-attachments/assets/e97bb68f-cc63-4029-9fbb-e51cb4591850" /> |
