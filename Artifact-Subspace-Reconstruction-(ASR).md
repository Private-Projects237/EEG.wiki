# Overview
To give a summary of Artifact Subspace Reconstruction (ASR) from some of the articles available on the topic.

### Artifact Subspace Reconstruction (ASR)

It was developed in 2013 by the Swartz Center for Computational Neuroscience. It seems to identify regions of noise related to Blinks or Jaw Clenches and can remove these artifacts and then reconstruct the clean EEG data. Visually, it seems to do a fantastic job at doing this, targeting both muscle noise and noise due to a bad channel.

![CleaningEEGdata](https://github.com/user-attachments/assets/273fb60c-de69-4bc2-bcdc-8739b38944fb)

Before you can use ASR, we need to have some prerequisites in order. These include:
- High-pass filtered data
- 