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

