# Overview
To give a summary of Artifact Subspace Reconstruction (ASR) from some of the articles available on the topic.

### Artifact Subspace Reconstruction (ASR)

It was developed in 2013 by the Swartz Center for Computational Neuroscience. It seems to identify regions of noise related to Blinks or Jaw Clenches and can remove these artifacts and then reconstruct the clean EEG data. Visually, it seems to do a fantastic job at doing this, targeting both muscle noise and noise due to a bad channel [The Artifact Subspace
Reconstruction Method](https://sccn.ucsd.edu/githubwiki/files/asr-final-export.pdf). 

![CleaningEEGdata](https://github.com/user-attachments/assets/273fb60c-de69-4bc2-bcdc-8739b38944fb)

Before you can use ASR, we need to have some prerequisites in order. These include:
- High-pass filtered data
- Data must be full ranked (do not re-reference before this step)
- Remove misc channels before hand

### Background

ASR was developed by Christian Kothe to be run online. Makoto Miyakoshi asked Kothe to create it for offline cleaning, which he did, and then Miyakoshi placed it in an EEGLAB plugin called `clean_rawdata()`. Then this code was later managed by the people at EEGLAB- to keep updating it. 'ASR operates as a sliding-window channel interpolation algorithm'. It identifies channels that are noisy using principle component analysis and then interpolates them with the data from clean channels. Before doing this, the algorithm identifies locations in the recordings that are considered the cleanest and uses those regions as a baseline/reference. Noisy data is then activity from channels that are 10-30 SD larger than the reference activity- this threshold can be set by the experimenter. There are other parameters (~30) that can be tweaked. For further information read [Artifact subspace reconstruction: a candidate for a dream solution for EEG studies, sleep or awake](https://pmc.ncbi.nlm.nih.gov/articles/PMC10710985/).


### Need for Artifact Subspace Reconstruction 
EEG records brain signals and portable technology has allowed this to be done while subjects are moving and performing activities. A draw-back is the added movement introduces noise into the data- aka more artifacts that traditional stationary recordings. Independent Component Analysis (ICA) is typically used to clean EEG data and its mostly done offline due to its computationally demanding calculations. This decomposes signals into independent components, each representing different brain and non-brain sources. Components that represent artifacts can then be removed manually or artificially. ICA is not perfect and there is some noise that it may not be able to identify typically known as 'non-biological artifacts'. These artifacts can include cap and cable movement. 

A solution for identifying and fixing this type of noise is artifact subspace reconstruction (ASR). It needs clean data to do this. This statistical method can do this because it assumes, just like most cleaning approaches, that non-brain signals produce a large amount of variance in the EEG data and can 'therefore be detected based on their deviant statistical properties in the principal component analysis (PCA) subspace'. ASR works by processing data in chunks of 500 ms, thus it is computationally quick and not as complex. 

For further explanation, ASR takes the covariance matrices of the EEG data and decomposes them to detect artifacts using 'Euclidean geometry'. However, authors have argued that an even better approach is to do ASR using Riemannian geometry. Their study showed that EEG data cleaned through rASR outperformed that of regular ASR by reducing the number of eye-blinks, improving the visual-evoked potentials (VEPs) and had faster computation times. 

Unsure when exactly ASR was implemented but it looks like very early into the preprocessing pipeline after the EEG data have been band-pass filtered [A Riemannian Modification of Artifact Subspace Reconstruction for EEG Artifact Handling](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2019.00141/full)


### Artifact Subspace Reconstruction (ASR) vs Independent Component Analysis (ICA)

ICA is a popular EEG cleaning method that is able to separate artifacts from brain signals. Classifiers can then be applied to identify the artifact components and remove them. ICA, however, only deconstructs the information from signals that is consistent/repetitive. This makes it great for isolating components related to eye-blinks or brain-based activity. The downside is that it is unable to develop components that represent short irregular transient noise- that usually occur due to non-biological artifacts like impedance changes due to headset motions. Additionally and as mentioned, ICA is computationally expensive and works best when cleaning data offline. 

ASR was created in mind for these limitation in ICA. It is designed to target these transient (not common) or large amplitude artifacts. It does this by using principle component analysis for short segments of EEG data and identifying components of large variance, throwing them out, then reconstructing the data with the remaining clean components. However, it does this by first identifying segments in the EEG data that are clean, and using that information as a baseline for the thresholds that it will later use for rejecting components. 

A study tested the effectives of ASR on 10 subjects performing a sustained attention driving task. Due to the nature of the task, there was an expectation for eye-blinks, eye-movement, scalp muscle artifacts and other headset motions to be present in the data. They used ASR on the data from the open source plugin function `clean_rawdata()` in EEGLAB. They study's main focus was seeing how different ASR threshold parameters influence the data quality after cleaning. Their conclusions indicate that ASR is an effective approach to removing noise from EEG data. The authors suggest that a ASR cutoff parameter between 10 to 100 is sufficient, by removing artifact and eye-related components while leaving brain related components in the data. For more information, please view [Evaluation of Artifact Subspace Reconstruction for Automatic EEG Artifact Removal](https://ieeexplore.ieee.org/abstract/document/8512547?casa_token=yOA3hcgFeDwAAAAA:CihIbRlgkxX3XSnq2kkcy41onWFoPGDAMNF6rt7O2E4THeUU1GlfkbybKDc5lFoiAJOm5rP7sw)







