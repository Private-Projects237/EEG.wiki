# Creating a new Workspace

## Login to Brain Products

https://www.brainproducts.com/downloads/cap-montages/

Download 'actiCAP_Xpress_Twist.zip' for the dry-EEG workspace.

Save this file in the Grigorenko Lab (Z:) directory in ONR.

Open the following folders:

- actiCAP Xpress Twist 32 > actiCAP Xpress Twist for actiCHamp
- Identify the .bvef file



# Open BrainVision Recorder

Make sure that the amplifier is connected to the battery.

Make sure the electrodes are connected to the amplifier.

File > New Workspace

- 'Data Files Settings': Leave as is
- 'Amplifier Settings': Scan for amplifier and the click on 'Use Electrode Position File'. Click on 'Browse' and identify the .bvef file from above. Once clicked, Import Amplifier Channel Table. You will get an error for the ground electrode but that is okay. This will change all of your channels to the 10-20 system. Keep the Sampling Rate (Hz) at 500 and the number of channels should be 32. We can have the reference channel be 13 (Pz).
 
- 'Software Filter': Remove filters from the 'Raw Data Saving Filters' tab. We do not want the data to be saved with any filters- instead we will do that later with EEGLAB. Click on 'Display Filter' and enable the filters for this tab. For 'Low Cutoff Filter', use 0.5 Hz and for 'High Cutoff Filter', use 45 Hz. The 'Notch Filter' should be kept at 60 Hz in NA but reduced to 50 Hz in other countries.  