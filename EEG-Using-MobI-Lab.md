# Overview

There have been several issues occurring recently using functions from MoBI Lab. These functions are important for embedding the markers onto the EEG data. The function of this wiki is to report potential situations which causes MoBI Lab functions to not operate as intended.


## Installing MoBI Lab

First open EEGLAB and click on File > Manage EEGLAB Extensions. It will take a few seconds for a new window to appear. Afterwards, search for 'MoBi' and download the latest version (ex: Mobilab)

## Operating MoBILab within the Gui

- We see that a successful installation lead to a new drop down menu. The only functions we will be using from MoBI is 'Import XDF file' and 'Export to EEGLAB'

<img width="482" alt="Screenshot 2024-11-20 at 10 52 19 PM" src="https://github.com/user-attachments/assets/4133a176-fce1-423b-8797-f887f0e02eef">

## Importing XDF Files

- MoBI is different in that it is able to open all streams within an XDF and have the ability to specifically merge the marker and EEG streams together.

- To do this manually, we can use the 'Import XDF file' option and then direct to the .xdf file of interest. Afterwards, MoBI lab will create a directory that saves streams information from that recording and then show up a window to merge the markers and EEG together. The function to run this in MATLAB is:

```
% File_Name: The pathway and file name of the .xdf file
% MoBI_Folder: The pathway and folder name to the directory that will contain all stream information

tic
mobilab.allStreams = dataSourceXDF(File_Name , MoBI_Folder);
toc
``` 

- Below is an example of instructing MoBI Lab to open an .xdf file saved on the Desktop. Reading .xdf files takes anywhere from 10-60 minutes, sometimes longer.  

- **Before** you run the code or the function below, make sure that no folder with stream information already exists. As of right now it may be possible that this can interfere with how the function works.  

<img width="421" alt="Screenshot 2024-11-20 at 10 56 43 PM" src="https://github.com/user-attachments/assets/cb1df71e-87f6-40f2-827c-bb8c190103f0">

```
\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf
\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG
```


## Successful Reading of Streams


| Stream Head | Stream Left Hand |Stream Right Hand |
| ------------- | ------------- |----- |
| <img width="342" alt="Screenshot 2024-11-20 at 11 11 06 PM" src="https://github.com/user-attachments/assets/72977e99-0b12-43af-8f65-ad605a987bb9"> | <img width="342" alt="Screenshot 2024-11-20 at 11 11 31 PM" src="https://github.com/user-attachments/assets/65cde843-922d-42d5-9694-77192ff63c8a"> | <img width="342" alt="Screenshot 2024-11-20 at 11 11 51 PM" src="https://github.com/user-attachments/assets/89027678-399a-4cb0-aa04-5b758b9b7796"> 

| Stream Markers |Stream actiCHamp |Stream Eye |
| ------------- | ------------- |----- |
| <img width="342" alt="Screenshot 2024-11-20 at 11 12 07 PM" src="https://github.com/user-attachments/assets/f44ea562-2616-48be-ae00-d8f801ead807"> | <img width="342" alt="Screenshot 2024-11-20 at 11 12 26 PM" src="https://github.com/user-attachments/assets/8278c6d6-5a6c-43a0-9c57-c00cbca6bcdc"> | <img width="342" alt="Screenshot 2024-11-20 at 11 12 46 PM" src="https://github.com/user-attachments/assets/adfeef38-7033-4b14-a4e6-2eee5c584677"> |

- Additionally you will be notified that streams have been loaded and you will not see any warnings with the exception of the Markers since they have (and are expected to have) a sampling rate of 0. 

|Loaded Objects |
| ------------- |
|<img width="303" alt="Screenshot 2024-11-20 at 11 15 19 PM" src="https://github.com/user-attachments/assets/b4777e4a-1067-4ebd-b403-63997d0fa7f7">|

- When it comes to the Workspace, you will see a mobilabApplication object called mobilab. Inside of it you will see a 1x6 dataSourceXDF object that contains information about each stream within the 'item' field. Here we can get information about the stream and even view the data saved in the 'data' field. However, do to its size, it will not open up entirely.

|actiCHamp Item |
| ------------- |
| 


 |
 
