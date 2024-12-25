# Overview


# Overview of possible preprocessing steps
- data preprocessing is often data-, study-, and lab-specific.
- Preprocessing is everything you need to do to the data so you can analyze it
- Preprocessing is time-consuming, tedious, not science (it's signal processing), not fun, requires you to do it well so you can do it once.
- Processing is likely analyzing the data
- Processing (analyzing) is hypothesis-drive, exploratory, the mean of science, hopefully fun and often done multiple times. 

### Possible preprocessing steps
- Import data into MATLAB (more than 95% of the field uses MATLAB)
- High-pass filter (e.g., .5 Hz)
    - This can vary, the idea is to remove slow drifts because they are artifacts
- Import channel locations
- Reference EOG, EKG, EMG
- Epoch data around important events
    - Cutting out the data you are not interested in analyzing
- Substract pre-stimulus baseline
    - You might compute the average voltage potential from each channel from minus 200 to 0 ms and then subtract that average from the remaining time course- this is the same as a high pass filter, ensuring the trials are at the same scale. 
- Adjust marker values
    - I think this means change the names of it or smt like that
- Manual trial rejection
    - Indicate which trials have bad data that should be excluded. People differ on how trial rejection should be done. Some say it should be an algorithm that rejects trials that it says are unusual. On the other hand, many different algorithms do not yet work very well, meaning it will reject good data or fail to reject bad data. Mike X Cohen suggests to do it manually. 
- Mark bad electrodes
    - Maybe you can interpolate the bad electrodes or you can remove them all together from the dataset. 
- Average reference EEG channels
    - When recording EEG online, electrodes are referenced to an electrode on the head like Cz or somewhere else like behind the left ear. You may want to re-reference all of the channels to like an average reference- there are other choices available. Many people argue that average is the best. You must also make sure that what you re-reference to is clean! So that is why it is recommended to re-reference near the end of the pipeline. Additionally if you will do average reference, again if there are noisy electrodes present this will cause problems.
- Run ICA to clean data
    -  Run ICA, look at your components, and then remove a small set of components that you want to remove from your data. 

### ICA
- We are going to run independent component analysis (ICA) in EEGLAB to decompose the multi channel signals into a series of component that are maximally/statistically independent of each other, and that all together will account for all of the variance in the multi-channel data. 
- Once it's done, you can press the following:
    - Plot > Component activations (scroll)
- This window will show you the activity of each component, the earlier components are much more informative than the later, so we can view for example the first 13 out of 66. 
    - Settings > Number of channels to display
- These components look similar to your typical channels, but they have repetitive characteristics in the signal that give you a clue about what they represent. For example, large repeating peaks will indicate that is a blink component. 
- Below is an example of what these components will look like (not including topography)

- Since the components from above may not be super reliable- or they are missing other useful information that will help us determine if they are in fact an artifact, we can look at their topography.
    - Tools > Inspect label or component by map
    - View the first 20 (any components after that are not worth thinking about)

![IMG_7220](https://github.com/user-attachments/assets/eaa812b9-6d88-4929-9cb9-c32db3368b4c)

- If we look only at the component without topography, we would think that the signal is just noise. However, when we view the image of the component, we see that we have a nice posterior-central component which is definetely coming from the brain. 
![IMG_7221](https://github.com/user-attachments/assets/9deb2033-1d96-4968-8f76-da6c3b556aee)

- If we click on the component one, again on the left we can see the topography, on the right the blue line indicates the ERP of this component time series. The box above the blue line (the blue/red color box) represents all of the individual trials. Each individual trial is a row in this image. The colors represent the voltage, with red meaning a higher voltage and blue meaning a lower voltage. We can see there is red where in the blue line there is a peak, indicating this task relevant pattern is consistent across the paradigm. On the bottom the graph represents the spectrum- at the very end of the right side we see line noise. However, overall the spectrum shows what a typical brain pattern component looks like. We have a 1/f (decrease) in **energy**  as increase in frequency and we have this deviation around 9 Hz. These two characteristics is what to be expected for a task relevant component. 

![IMG_7222](https://github.com/user-attachments/assets/5aa8ac8f-b5c5-4577-a65f-901054fc6e83)

- Now let's look at component 2, which we believe is a eye-blink. Starting with the topography, we can see that it is very anterior, all coming from the face, which is what we expect from an eye-blink component. Moving to the color box, we see that across the trials, they are occurring after the stimulus presentation not really during it. We can click on the blue line to magnify it- although this component clearly represents blings, on closer inspection it also carries a lit bit of signal with it. So there is some real task related brain activity that leaked into this component. This means that is rarely possible to purely separate signal from noise. In practice, signal and noise gets mixed together into every channel or component. So when you think about removing noise from data, it also means removing a little bit about signal. Thus, you need to decide what is worse- removing some noise and some signal or keeping in that noise with that signal. In this case it is best to remove. 

![IMG_7223](https://github.com/user-attachments/assets/0d95eb1b-e355-4297-97a1-a95dbd5c84b1)

- How do we know a component reflects an artifact?
- It can be difficulty but one thing we can look for is the smoothness of the man and the number of electrodes that we see contributing to the topography. For example, if you see big smooth low frequency topographies that change fairly slowly/gradually over space, that indicates that it is a real source of signal, not an artifact. In contrasts, if you have a topography that changes really quickly or the entire map is dominated by one signal electrode (ex: component 20), then is really suggestive of an artifact. Component 20 (below), we can see that there no strong task related responses (I think this means the blue line is not a larger ERP or smt). However, even with all of this in mind, Mike X Cohen will NOT be removing this component because it is all the way to the ear, which he does not care about and he is really reluctant to remove components that are not 1-12, since those are the most energetic- they are the ones that explains most of the variance in the EEG feature space. Therefore, given that component 20 contributes very little to the variance and has little noise in it, is it worth removing this noise along with the signal that it contains within it? Mike X Cohen thinks no. 

![IMG_7225](https://github.com/user-attachments/assets/7c1390e9-da3b-43df-bbd0-f42a913dac4a)

- Ideally, Mike argues you should remove only ONE component from your data that corresponds to the blink component. However, in other cases it might be worth removing another component like a strong EMG component. In this data, component 10 might reflect this. We can see it has a lot of line noise, however, the spectrum looks okay and the blue line is showing super clear response to the stimulus onset- so this is a strong visual evoked component, there is a lot of visual activity happening in this component. So here we have a good example of getting a component with both signal and noise in it- I would definitely not remove this component because although removing this component would remove the line noise in the spectrum, it would also be removing signal. Thus from this whole dataset, Mike X Cohen would only remove component 2 (the blink one). 

![IMG_7226](https://github.com/user-attachments/assets/b1b366dc-28f4-49dd-978d-6b484430331e)

- After removing Component 2, we can plot the signal trials and now we can see two lines overlapping- red and blue. First we want to see that MOST of the data are NOT different with and removing that component. We want to see that removing the component for the most part did nothing- very strong overlap between red and blue. However, where we suspect an artifact like blinks, we want that little region to differ.  

![IMG_7227](https://github.com/user-attachments/assets/018eb51d-f439-41e7-afdf-b4ad2f4b3597)

- However, there is still noise in the data after removing the blinks component. There is one channel were it shows line noise on channel number 61.  Mike x Cohen guesses that the line noise in that channel might be represented as component number 10. If that component were to be removed then that line noise would have gone away but we would have also lost a lot of signal.

![IMG_7228](https://github.com/user-attachments/assets/9de74bb6-21c4-4e17-bb29-8f364ed58b7a)

- We found another channel were it looks like there is some EMG muscle artifact. Who knows that may correspond to component 17 or 20- regardless we shouldn't really care. Keep in mind we should have some artifact in the data because it will never be perfectly clean. If we want perfectly clean data, then it would have to be simulated. Real data, particularly biological data are never going to be perfectly clean and that is why we collect a lot of data. My recommendation is to clean the data as gently as possible- we want have high quality signal with little noise but we need to keep in mind every time we remove noise we remove a little bit of signal. 
![IMG_7229](https://github.com/user-attachments/assets/a2749d08-e875-407e-baac-d8943c136f98)

### Signal Artifacts (not) To Worry About
- The optimal data cleaning strategy take the vary widely depending on
    - equipment we are using
    - experiments running
    - analyses planned
- Thus we should know which artifacts we should worry about in our data versus which ones we should acknowledge but ignore.
- Mike X Cohen recommends to visually inspect all of your data, let's say 10 trials in one window. Have a quick cursory glance at the raw data to give you a feel for what is going on. When you see big artifacts in the data, you can then chose to remove them or not. 
- A very common artifact to note are the eye-blinks. These are peaks seen in the EEG and they are much larger than the normal EEG. As we discussed, ICA can help you get rid of the blinks without actually deleting the data. We can also see in the image below, transient (present for a little bit) burst of high frequency activity (the lines get thickish) in the top channels at marker 1018 (pink). The question now is, should this trial be removed due to this artifact present? Mike X Cohen agrees it is an artifact but it is restricted in time (it is very transient) and it is also restricted in space- it is mostly present in the anterior channels near the forehead. Part of the reason we collect a lot of data for many many trials (many many minutes) is to be able to our analyses are **robust** to small weird infrequent noise like this.  

![IMG_7230](https://github.com/user-attachments/assets/a37074a5-bc72-45ed-ac1c-890295747c2b)

- Here we see a different screen that is showing a much larger artifact. Now we see dense high frequency activity that is longer in time and it is highly distributed in space (it is present in all electrodes). This is likely mechanical- maybe related to touching the cap or something like that, not present during the task- therefore we can remove this trial. If we look to the right where the cursor is pointing, here we can see some small artifacts, regardless he would keep it in, especially since it is spatially localized. 

![IMG_7231](https://github.com/user-attachments/assets/bd9bf706-2264-43b3-8339-496668862745)

- Another example of a transient artifact that affects all channels. Cohen would keep this in since it occurs before the stimulus is presented and corrected by the time it starts. This region is automatically going to geth thrown out- something related to a buffer effect that will be explained later.

![IMG_7232](https://github.com/user-attachments/assets/4498fd92-49a5-468c-8c3c-41254ab840da)


- Another example is the this image with two types of artifacts. The first is some EMG movement, notice this time it is NOT as transient, meaning that these bursts persist a bit longer than wanted (more than half a second), however it does not effect all channels, it is spatially restricted. The affect channels are in the posterior, maybe this indicates that the subject twitched their shoulder or moved their ear or something. This one is difficult to say in whether we want to remove it or not- it really comes down now to what channels you want to analyze. If the study is analyzing frontal channels, then we really will not care about the data quality going on in the back of the head. Another possibility is to run ICA and see if one of those components can reflect this noise and then remove it from the data. Lastly, we can see something really weird with an electrode, it looks like some artifact is occurring with the signal. One option is to just remove that electrode from the data and interpolate it, however, the downside is removing a channel completely removes any signal that would have been present in that channel. If that channel is of interest and the noise is present for a few channels then it would be better to just remove those trials than interpolating. There actually is an approach to do interpolation on **single trials**, so it keeps it isolated to those trials without messing with that channel for the remaining. A last approach would be to use ICA and see if it can be removed that way, but there also is a chance that ICA will have a mixture of that noise and signal, which again is problematic. The best thing to do is to keep a close eye on the data and if an electrode goes wonky, you can pause the experiment and fix it. 

![IMG_7233](https://github.com/user-attachments/assets/ad0a5f12-7260-48f7-a2ec-c761f69b8850)

### Topographical Maps
- Basically, it shows you voltage differences across the scalp in one or more time points. In reality, we can compare the voltage differences of individual channels, however, these maps sort of interpolate the space between electrodes and adds information there to make it easier to understand. Activity can indicate what is going on the brain. For example, a red circle in the back of the head could indicate the subject viewing a stimulus and a red-ish circle on the middle left part of the head could indicate motor movement. 

### Overview of time-domain analysis (ERPS)
- ERPs are not bad, but they are only one small fraction of analysis that can be done on EEG data. Below is a circle represents the total amount of information that is present in EEG (some of it is noise like muscle or heart beat, w/e). The ERP captures some of this information, but it is relatively small. In Mike X Cohen's opinion, Time-frequency is much better than from ERPs and some of that information is redundant. If you do time-frequency analysis you don't really need to do ERPs. From time-frequency we can also dive into spectral and connectivity. 

![IMG_7234](https://github.com/user-attachments/assets/d536028f-0c89-4cf3-9831-d8ec182f9498)


- So here we have 12 individual trials picked at random coming from the same electrode during an experiment. We see that individually, it does not look that informative- there are no consistent patterns. On panel B we see 99 trials and the grey lines show all trials overlayed on top of each other. The black line is the event related potential, which is created by averaging the voltage levels at each time point for all of the trials. What we see in C) is the same black line but just zoomed in. So what we instantly notice back at B) is that the black line is much smaller than the grey area. Why is that? Whys is there more variability at the single trial level than the average? There are two reasons, one is that part of the variability is noise and the other is that there is variability in the single trial data that is lost in the ERP averaging. That is a distinction between phase locked and non phased lock activity. 

![IMG_7235](https://github.com/user-attachments/assets/fa4bb89f-a628-42eb-be0f-53c508ef0642)

- Here is the origin of ERPs and their interpretation. People in the past came up with modular process models of what happens in the brain, so we have an input stimulus and an output behavior and in the middle there is all these different things happening in the brain. The theory is that there are different modules that take place in different points in time- so like there might be a module doing some low level sensory decoding which gets sent to a higher level vision decoding and then you have some cognitive decision process then motor execution and finally the behavior. So the ERPs (deflections) are thought to represent the activation of different cognitive modules. The ERP method is also very old school because it is so easy to compute. 

![IMG_7236](https://github.com/user-attachments/assets/94e1194e-46f7-4740-9b3c-5a509a51573c)

- Information gets lost in simple time-domain averaging, we can illustrate this through simulations. On the left we see individual trials of data (simulated), and in the middle we see what happens when we start to average some of the trials and ending with all six trials averaged at the bottom. What we see is in the original recordings we are seeing something interesting, some pattern but that goes away after we start averaging information, instead getting a flatline. Thus, it would make us think (incorrectly) that the brain is doing nothing, which is not true. The information gets lost because this is **non-phased locked dynamics**. We see that the exact timing of the deflection is varying a bit on each trial- so the positive and negative deflections at different times get cancelled out. Now, if we did an analysis in the time-frequency domain, we would get what we see on the plots to the right. In those plots we retain all of the information. 

![IMG_7237](https://github.com/user-attachments/assets/81992bb3-f136-4899-8ce2-1685be99a5dc)


- One last example, we see that one trial we have a lot of deflection- when 100 trials are averaged this deviation gets decreased dramatically. Now in the time-frequency representation, we can see there is meaningful information in the signal that is invisible in ERPs

![IMG_7239](https://github.com/user-attachments/assets/45dcebab-9bd0-45e3-b823-c24d319883b0)




 

