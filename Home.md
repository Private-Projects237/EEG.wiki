Welcome to the MATLAB/EEG Concepts wiki!


## MATLAB (Overview)

- Data structures in MATLAB you should be familiar with so you can write adequate code for the preprocessing pipeline: [MATLAB Data Structures to Know](https://github.com/Private-Projects237/EEG/wiki/MATLAB-Data-Structures-to-Know)

- Indexing from MATLAB data structures is critical to extract and/or manipulate EEG data information correctly: [MATLAB Indexing from Data Structures](https://github.com/Private-Projects237/EEG/wiki/MATLAB-Indexing-from-Data-Structures)

## FieldTrip
- A tutorial for cleaning and generating ERPS from an MMN study: [Preprocessing and event-related potentials in EEG data](https://github.com/Private-Projects237/EEG/wiki/Preprocessing-and-event%E2%80%90related-potentials-in-EEG-data)
- A tutorial for cleaning and preprocessing resting-state EEG data: [Cleaning and processing resting-state EEG](https://github.com/Private-Projects237/EEG/wiki/Cleaning-and-processing-resting%E2%80%90state-EEG)
- A tutorial for running for doing Fourier analysis using FieldTrip: [Fourier analysis of neuronal oscillations and synchronization](https://github.com/Private-Projects237/EEG/wiki/Fourier-analysis-of-neuronal-oscillations-and-synchronization)
- This is a guide for running time-frequency analysis and for doing spectral analysis on resting-state EEG data: [Time-frequecy and spectral analysis](https://github.com/Private-Projects237/EEG/wiki/Time%E2%80%90frequency-and-spectral-analysis)
- This is a guide that I came up to go into detail of the data structure that is used by FieldTrip and how we can generate our own dummy data to be compatible with this structure: [Generating Dummy Data Compatible with FieldTrip](https://github.com/Private-Projects237/EEG/wiki/Generating-Dummy-Data-Compatible-with-FieldTrip)
- This is a comprehensive guide in creating dummy resting-state EEG data in a FieldTrip structure and visualizing it to check for noise. Additionally, we will also be generating an amateur dirty resting-state EEG dataset to see if our visualization techniques can capture it: [Generating and Visualizing Resting-state EEG Data](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Resting%E2%80%90state-EEG-Data)
- This guide builds on the **Generating and Visualizing Resting-state EEG Data** by using functions to generate and plot data. The advantage is that we can generate several EEG datasets and obtain visualizations from them easily to better understand what is going on: [Generating and Visualizing Resting-state EEG Data (Part 2)](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Resting%E2%80%90state-EEG-Data-(Part-2)) 
- This guide will be to familiarize ourselves with common EEG artifacts. We have generated functions that will insert them into EEG data and see how their introduction affects the EEG data in the time and frequency domain: [Generating and Visualizing Common EEG Artifacts](https://github.com/Private-Projects237/EEG/wiki/Generating-and-Visualizing-Common-EEG-Artifacts)
- This guide will walkthrough ways of removing noise from resting-state EEG data and quantify how well the technique worked: [Removing common artifacts from simulated rsEEG data](https://github.com/Private-Projects237/EEG/wiki/Removing-common-artifacts-from-simulated-rsEEG-data)
- This guide will discuss how to save and load the output of the different cleaning functions during the EEG preprocessing period. [Saving Preprocessing Function Outputs and Exporting them into R](https://github.com/Private-Projects237/EEG/wiki/Saving-Preprocessing-Function-Outputs-and-Exporting-them-into-R) 
- Here we will walk through cleaning a simulated rsEEG dataset that had several types of noise introduce into it [rsEEG Cleaning Pipeline for Simulated Data and Noise](https://github.com/Private-Projects237/EEG/wiki/rsEEG-Cleaning-Pipeline-for-Simulated-Data-and-Noise)


## Preprocessing EEG Data Based on the Literature
- This guide will summarize recommendations from multiple studies on how to clean or preprocess resting-state EEG data: [Literature Review on Preprocessing Resting-State EEG Data](https://github.com/Private-Projects237/EEG/wiki/Literature-Review-on-Preprocessing-Resting%E2%80%90State-EEG-Data)

## Installing BrainVision Recorder
- A guide to installing BrainVion Recorder: [Installing BrainVision Recorder](https://github.com/Private-Projects237/EEG/wiki/Installing-BrainVision-Recorder)

## Creating a workspace (BrainVision Recorder)

- Create a workspace for dry-EEG: [Creating a Workspace for Dry-EEG](https://github.com/Private-Projects237/EEG/wiki/Creating-a-Workspace-for-Dry%E2%80%90EEG)

## Google Chrome Remote Desktop

- View how to remote desktop to any computer using Google Chrome: [Google Chrome Remote Desktop](https://github.com/Private-Projects237/EEG/wiki/Google-Chrome-Remote-Desktop)


## 64 Electrode Cleaning Pipeline

- This page is comprised of studies of **adolescents or adults** that cleaned 64 wet EEG: [64 Electrode Wet EEG Preprocessing Pipeline](https://github.com/Private-Projects237/EEG/wiki/64-Electrode-Wet-EEG-Preprocessing-Pipeline)

## Developing a Cleaning Pipeline for dry-EEG

- Here we will be providing a detailed guide for a potential dry-EEG cleaning pipeline: [Developing a dry-EEG cleaning pipeline](https://github.com/Private-Projects237/EEG/wiki/Developing-a-dry%E2%80%90EEG-cleaning-pipeline)


## EEG Papers to Read

- A list of papers that are highly recommended to read: [EEG Concept Papers](https://github.com/Private-Projects237/EEG/wiki/EEG-Concept-Papers)

## MoBI Lab

- The following page will taking a deep look into MoBILab [EEG Using MobI Lab](https://github.com/Private-Projects237/EEG/wiki/EEG-Using-MobI-Lab) 

## Artifact Subspace Reconstruction (ASR)
- Here is some information relation to [Artifact Subspace Reconstruction (ASR)](https://github.com/Private-Projects237/EEG/wiki/Artifact-Subspace-Reconstruction-(ASR))


## Independent Component Analysis (ICA)
- Here is background information on [Independent Component Analysis (ICA)](https://github.com/Private-Projects237/EEG/wiki/Independent-Component-Analysis-(ICA))

## Using ICA and IC Label/MARA

- The code to run IC Label or MARA after ICA: [MARA and IC Label](https://github.com/Private-Projects237/EEG/wiki/MARA-and-IC-Label)

## EEG FFT vs Welch Method

- A comprehensive view of FFT and the Welch method inspired by code and information from Mike X Cohen's course [FFT and Welch Method in MATLAB Comprehensive Overview](https://github.com/Private-Projects237/EEG/wiki/FFT-and-Welch-Method-in-MATLAB-Comprehensive-Overview)

- Custom welch function vs pwelch function [custom welch function vs pwelch function](https://github.com/Private-Projects237/EEG/wiki/custom-welch-function-vs-pwelch-function)

## EEG FFT (Outdated)

- Some background information on FFT: [FFT in MATLAB Overview](https://github.com/Private-Projects237/EEG/wiki/FFT-in-MATLAB-Overview)

- How to use FFT to calculate amplitude, power, and power (dB): [FFT in MATLAB Calculating Power (dB)](https://github.com/Private-Projects237/EEG/wiki/FFT-in-MATLAB-Calculating-Power-(dB))

- Running FFT on EEG data [Running FFT on EEG data in MATLAB](https://github.com/Private-Projects237/EEG/wiki/Running-FFT-on-EEG-data-in-MATLAB)


## EEG Courses
- [Mike X Cohen Complete Neural Signal Processing and Analysis: Zero to hero (47 hours)](https://github.com/Private-Projects237/EEG/wiki/Mike-X-Cohen-Complete-Neural-Signal-Processing-and-Analysis:-Zero-to-hero-(47-hours))

