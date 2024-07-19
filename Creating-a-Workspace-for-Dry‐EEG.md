## Creating a new Workspace

## Login

https://www.brainproducts.com/downloads/cap-montages/

Download 'actiCAP_Xpress_Twist.zip' for the dry-EEG workspace.

# Insert Smt ehre

Open BrainVision Recorder.
- Make sure that the amplifier is connected to the battery
- Make sure the electrodes are connected to the amplifier

File > New Workspace

- 'Data Files Settings': Leave as is
- 'Amplifier Settings': Scan for amplifier. Make sure the electrodes are named correctly, if not you can rename them. Also make sure you have the correct number of channels. You can pick which electrode to function as the reference but we will leave channel 13 (Pz) as the reference for now.
- 'Software Filter': Remove filters from the 'Raw Data Saving Filters' tab. We do not want the data to be saved with any filters- instead we will do that later with EEGLAB. Click on 'Display Filter' and enable the filters for this tab. For 'Low Cutoff Filter', use 0.5 Hz and for 'High Cutoff Filter', use 45 Hz. The 'Notch Filter' should be kept at 60 Hz in NA but reduced to 50 Hz in other countries.  