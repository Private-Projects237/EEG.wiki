# Overview

### MATLAB: EEG dataset
- We don't need EEGLAB to do the following. 
- We can open the EEG dataset using `load` followed by the filename (not including extension)
- We can use the `whos` function to get some information on the objects in the Workspace
- We can then type `EEG` to get some descriptives on our EEG data in the Command Window
- EEG the object is called a 'struct' and within it are 'fields'.
- There are fields in the struct that are important to note (we will cover others later)
    - nbchan: The number of channels in the recording
    - trials: The number of trials
    - pnts: The number of time points per trial
    - srate: The sampling rate
    - xmin: For each trial, this is the smallest time point (left part of the range)
    - xmax: For each trial, this is the largest time point (right part of the range)
    - times: A vector of time points
    - data: A matrix (cube) of data
    - chanlocs: This is for the channel locations

- When we type `EEG.chanlocs`, we see that another structure appears. So we have a structure within a structure. Here we have the names of the fields in the structure and they are all related to space. Since in this dataset, we have a 1x64 struct- we can use the parenthesis to index this information for a specific channel, like channel 10.

```
EEG.chanlocs(10)
```

<img width="301" alt="Screenshot 2024-12-25 at 2 05 06 PM" src="https://github.com/user-attachments/assets/f352c122-6e78-4789-9369-6e685c1dbe7b" />

So this tells us channel 10 is located and X, Y, Z coordinate. We can actually plot the location of all the channels with the following code:

```
plot3([EEG.chanlocs.X], [EEG.chanlocs.Y], [EEG.chanlocs.Z])
plot3([EEG.chanlocs.X], [EEG.chanlocs.Y], [EEG.chanlocs.Z], 'ko', 'markerfacecolor', 'm')
axis square
```
| First Line of Code| Second & Third Line of Code|
|--------------------|------------------|
|<img width="517" alt="Screenshot 2024-12-25 at 2 07 52 PM" src="https://github.com/user-attachments/assets/ce1a6a88-0387-4587-8fbd-b49e8346c728" />| <img width="517" alt="Screenshot 2024-12-25 at 2 09 31 PM" src="https://github.com/user-attachments/assets/57a1f813-88e8-44e2-8d03-acde98b0fde4" /> |

- We can also rotate the graph to view all of the channel locations. 
- Now we are going to plot some ERPs
- We can calculate the ERP by using the `mean()` function since an ERP is literally just averaging timepoints across trials. The '3' is an argument place into mean to indicate we want to average the trials together- so the final result is an averaged voltage (deviation) across time for all channels.

```
erp = mean(EEG.data, 3);
```

Now that we have calculated this, we can then plot the ERP for one of the channels. So we will list the channel names using `{EEG.chanlocs.labels}` and then plot one of them. We can plot for example channel 'FCz' with the following code:

```
% pick a channel and plot ERP
chan2plot = 'FCz';

figure(1), clf
plot(EEG.times,erp( strcmpi({EEG.chanlocs.labels},chan2plot) ,:),'linew',2)
xlabel('Time (ms)'), ylabel('Activity (\muV)')
set(gca,'xlim',[-400 1200])
```
- To explain the code above, we are only plotting one specific channel, which is the one inside of the object 'chan2plot'. The function `strcmpi` is comparing all of the names inside of `{EEG.chanlocs.labels}` and comparing it to 'chan2plot' while ignoring for case. Once it finds it, it then keeps all of the information from the time points `(:)`. We can then just modify the object 'chan2plot' to see how the ERPs look like for other channels.

| FCz ERP|
|--------|
| <img width="517" alt="Screenshot 2024-12-25 at 2 37 51 PM" src="https://github.com/user-attachments/assets/db3d7e4d-9619-42af-873f-0471b75b65c8" /> |

Now let's do something else, where we look at the topographical location, meaning obtain the information from all channels but at one time point. Essentially we are going to slice the data in the other way. The goal is to get the topographical location at 300 ms but we need to do some work to get here. We will start with the `EEG.times` files, which will produce time points from -1000 ms to 1500 ms. These values do not go up by 1, instead they go up by 4 ms due to the sampling rate being ~250. What we want to do is get the index of `EEG.times` where this time point value is closets to 300 ms. We can do this by taking all of the time points and subtracting them by 300, which is the time point we want. From this vector, we chose the smallest value since that one is closet to 300 ms. We can now save it as `[~, tidx]` where the squiggly line represents the smallest value and the `tidx` represents the index of where that value was. Thus, now an object `tidx` appears on the Workspace with that index value. The function `topoplotIndie()` is custom made and is currently saved in the Udemy Section 2 MATLAB script folder. 


```
%% plot topographical maps
time2plot = 300; % in ms

% convert time in ms to time in indices
[~,tidx] = min(abs(EEG.times-time2plot));

% make a topographical map of the ERP at only this time point.
figure(2), clf
topoplotIndie(erp(:,tidx), EEG.chanlocs);
title([ 'ERP from ' num2str(time2plot) ' ms' ])
colorbar
```
| Topographical Map at 300 ms| Topographical Map at 400 ms|
|----------------------------|-----------------------------|
|<img width="517" alt="Screenshot 2024-12-25 at 3 06 38 PM" src="https://github.com/user-attachments/assets/2ef1f5d7-edf5-4e73-bfc7-df83f308fa92" />| <img width="517" alt="Screenshot 2024-12-25 at 3 14 54 PM" src="https://github.com/user-attachments/assets/26c8dcbb-8fc2-4d00-80c2-adb89621cfd5" /> |

- We can corroborate that this was done correctly by comparing the results in the topography back to the one about the single channel across time points. So if we view the color on the center electrode (Cz) plus go one up (FCz), we can see that it is blue which represents 0. Now if we go back to the previous time-domain plot and look at 300 ms, we will also see that the voltage is around 0! Now again if I change the topographical map to represent 400 ms, now we will see that the color is like greenish indicating the voltage is closer to 5-6, again we can see this similarity in the time domain plot. 

### MATLAB: V! dataset (Rats)

- We now load in 'v1_laminar', which loads in 3 objects into your workspace: csd, srate, timevec. The 'csd' is the dataset and stands for current set density. So from its dimensions (16x1527x200), we can see there are going to be 16 channels, 1527 time points, and 200 trials/repetitions. The variable srate is a scalar (one number) and timevec is the vector of time points- not surprisingly it is the same size as the second dimension of the csd. The sampling rate is 762.

- Now lets plot the ERP from channel 7 in one line of code!

```
% plot ERP from channel 7 in one line of code!
figure(3), clf
plot(timevec, mean(csd(7,:,:),3))
hold on
plot(get(gca,'xlim'),[0 0],'k--')
plot([0 0],get(gca,'ylim'),'k--')
plot([0 0]+.5,get(gca,'ylim'),'k--')
xlabel('Time (s)'), ylabel('Activity (\muV)')
set(gca,'xlim',[-.1 1.4])
```

| Channel 7 ERP|
|--------------|
|<img width="517" alt="Screenshot 2024-12-25 at 3 35 33 PM" src="https://github.com/user-attachments/assets/ec7d257c-1276-4bf5-a2b2-f63b272301e2" /> |

- So here we have a time vector of -.5 to 1.5 seconds. Something interesting is occurring at 0 that causes a deflection and then maybe another interesting event is occurring at .6 seconds which causes another deflection plus some high frequency activity (gamma). 

- The next thing we can do is plot the depth-by-time image of the ERP by averaging over trials. So the 'channels' do not represent channels on the head of the rat, instead they represent cortical depth, or how deep did the electrode penetrate the cortex (smt like that). We can use that information to plot energy over time- this is what we see below.

```
figure(4), clf
contourf(timevec,1:16,squeeze(mean(csd,3)),40,'linecolor','none')
set(gca,'xlim',[0 1.3])
xlabel('Time (sec.)'), ylabel('Cortical depth')
```

| Power Over Time by Cortical Depth|
|--------------|
|<img width="517" alt="Screenshot 2024-12-25 at 3 41 51 PM" src="https://github.com/user-attachments/assets/31825d12-59d0-4d09-bc75-91870f3b047f" />|

- So here we see space is on th ey-axis and we can see activity over time. How do we interpret this? Well let's look at 0.1 seconds (same time window), we have blue at a cortical depth of 10 and red at a cortical depth of 6- this can indicate the changes in ions, with blue meaning they are going into the neuron and red meaning they are going out of the neuron. At 0.6 seconds we see a similar pattern, again this is when the second stimulus was presented. It is also interesting to see that the phased-locked gamma oscillations are mainly happening in a couple of channels. What is important from this picture is that there are dynamics over time and dynamics over space. There are also dynamics happening at different frequencies but that is invisible in this plot- that will come later in the course.  

### Where to get more EEG data?

![IMG_7247](https://github.com/user-attachments/assets/1b431b23-b22f-4bcd-99fc-c06fc73fa088)


