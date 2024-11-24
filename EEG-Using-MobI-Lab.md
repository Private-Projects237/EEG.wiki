# Overview

There have been several issues occurring recently using functions from MoBI Lab. These functions are important for embedding the markers onto the EEG data and for saving all streams in respective folders. The function of this wiki is to:

- Report the outputs for two MoBILab functions ('Import XDF', 'Export to EEGLAB')
- Report what conditions lead to successful running of these two functions
- Show the output of an unsuccessful run
- Compare serial vs Parallel processing speeds (12 Core SAS PC)
- Explore Event (Marker) Exporting 


## Prerequisites

- Due to several failed MoBI Lab function attempts, the following guide was produced with the following parameters:
- MATLAB: 9.11 (R2021b)
- EEGLAB: V2022.0
- MoBILAB: 20210924
- Functions were used through the GUI
- .xdf file was saved on the server and access without a Symbolic Link nor the full '\\times.files.uh.edu\' pathway
- The full pathway to the .xdf file (including it) was **43** characters


| MATLAB Version  | EEGLAB Version | MoBILAB Version |
| ------------- | ------------- | ---------- |
| <img width="642" alt="Screenshot 2024-11-21 at 3 53 15 PM" src="https://github.com/user-attachments/assets/88d232d7-0b6f-4a59-a445-69f26830cc60"> |  <img width="368" alt="Screenshot 2024-11-21 at 3 54 01 PM" src="https://github.com/user-attachments/assets/67c02784-1c5a-436a-840c-9e24cb7652e6"> |  <img width="309" alt="Screenshot 2024-11-21 at 3 56 36 PM" src="https://github.com/user-attachments/assets/676aa56f-016c-482e-8054-f0732174096c"> |



## Installing MoBI Lab

First open EEGLAB and click on File > Manage EEGLAB Extensions. It will take a few seconds for a new window to appear. Afterwards, search for 'MoBi' and download the latest version (ex: Mobilab)

# Part 1: Importing XDF Files

## Operating MoBILab within the GUI

- We see that a successful installation results in a new drop down menu. The only functions we will be using from MoBI is 'Import XDF file' and 'Export to EEGLAB'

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

![Screenshot 2024-11-21 at 2 38 13 PM](https://github.com/user-attachments/assets/8b8a430b-00a6-4f36-9d70-8b5417c6da1b)

```
% File Name
M:\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf

% MoBI folder
M:\Data\RAW_DATA\MoBI\001_Day1_GnG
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

- When it comes to the Workspace, you will see a mobilabApplication object called mobilab. Inside of it you will see a 1x6 dataSourceXDF object that contains information about each stream within the 'item' field. Here we can get information about the stream and even view the data saved in the 'data' field. However, due to its size, it will not open up entirely.

|actiCHamp Item | Markers Item| Eye Tracking Item | Left Hand Item | Head Item|
| ------------- |------ |------ |---- |---- |
| <img width="279" alt="Screenshot 2024-11-20 at 11 22 51 PM" src="https://github.com/user-attachments/assets/6763eebb-0f2e-4ab2-9979-cadbd262e1ac"> | <img width="279" alt="Screenshot 2024-11-20 at 11 23 47 PM" src="https://github.com/user-attachments/assets/f7007ab1-23ea-4395-a7d4-be84616680f9"> | <img width="279" alt="Screenshot 2024-11-20 at 11 24 43 PM" src="https://github.com/user-attachments/assets/f447199a-40c0-469c-b1c6-d56aa3fe5f95"> | <img width="279" alt="Screenshot 2024-11-20 at 11 26 01 PM" src="https://github.com/user-attachments/assets/1ce39a15-d34a-4c91-9173-cbabb92d476a"> |<img width="279" alt="Screenshot 2024-11-20 at 11 26 53 PM" src="https://github.com/user-attachments/assets/a2ffd672-3322-439a-bf5f-818319f27d7d">|
 

# Part 2: Exporting EEG and Markers to EEGLAB

### Merging/embedding the markers onto the EEG

- Here we manually tell MoBI Lab which of the streams on the left is the EEG data and which of the streams of the right is the markers. It then takes this information and embeds the markers onto the EEG while discarding information from other streams. This window should appear automatically but it can also be manually opened (after reading in streams) by clicking 'Export to EEGLAB'.

<img width="514" alt="Screenshot 2024-11-20 at 11 28 16 PM" src="https://github.com/user-attachments/assets/b22f8d11-65a2-44d6-a300-b947cdb113d4">

### Merging/embedding the markers onto the EEG outcome

- Here we see an output indicating that a new .set file (EEG file) was created in the folder that was created earlier by MoBILAB.

| Created EEG Ouput|
|-------|
|<img width="950" alt="Screenshot 2024-11-20 at 11 43 27 PM" src="https://github.com/user-attachments/assets/769d29c8-7367-4fff-90ad-ee66e8e83c63">|

- We can verify that this file exists by going to the directory from above.

| Inside MoBI Directory|
|-------|
|<img width="585" alt="Screenshot 2024-11-20 at 11 48 56 PM" src="https://github.com/user-attachments/assets/4188b3e1-dd81-4aa2-8ebf-99dd7c0f8470">|

- Visual inspection of the EEG data shows that the markers were embedded onto the EEG data. However, notice that this recording only saved the EEG channels but did not save any of the aux channels. This is problematic since we will need to verify that the markers are directly on top of photo sensor activation in the full EEG recordings.

| EEG with Markers (Missing Aux Channels) |
|-------|
|<img width="627" alt="Screenshot 2024-11-20 at 11 54 20 PM" src="https://github.com/user-attachments/assets/c716fe19-0e2d-43e5-a8e6-86b0ee39d22b">|

# Part 3: Conditions Needed For Successful Run

## MoBILab Tests

- As mentioned, there have been several instances where this process has turned out unsuccessful. We will now be testing different ways to run these functions to identify what circumstances may be causing problems.


*Pathway Lengths*
| Test Description | MATLAB Version  | EEGLAB Version  | MoBILAB Version|  Used the GUI  | Used Code| File Pathway | File Path Char Num |Time Elapsed?| Successful?|
|-----------------|------------------|-----------------|----------------|----------------|----------|--------------|--------|------|-|
|  Regular GUI | 9.11 (R2021b) | 2022.0 | 20210924 | Yes   |  No   |  `M:\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  | 43  |  - |Yes  |
|  Using Code  | 9.11 (R2021b) | 2022.0 | 20210924 |  No   |  Yes   |  `M:\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  | 43  |  7.1 min |Yes|
|  Medium Pathway | 9.11 (R2021b) | 2022.0 | 20210924 |  No  |  Yes  |  `M:\Data\RAW_DATA\MoBI\AddedExtraEEGFolder\AnotherEEGFolder\001_Day1_GnG.xdf`  | 85 | 6.9 min |  Yes|
|  Long Pathway | 9.11 (R2021b) | 2022.0 | 20210924 |  No  |  Yes  |  `M:\Data\RAW_DATA\MoBI\AddedExtraEEGFolder\AnotherEEGFolder\AnotherFolderWithAReallyLongName\ThisIsAFolderWithALongNameToo\001_Day1_GnG.xdf`  | 161 | 6.8 min |  Yes|
|  Very Long Pathway | 9.11 (R2021b) | 2022.0 | 20210924 |  No  |  Yes  |  `M:\Data\RAW_DATA\MoBI\AddedExtraEEGFolder\AnotherEEGFolder\AnotherFolderWithAReallyLongName\ThisIsAFolderWithALongNameToo\LetsGetRidiculousWith\MakeThisPathwaySuperLongIntotheTwoHundreds\001_Day1_GnG.xdf`  | 239 | 7.2 min |  Yes|  

*Different Pathways*
| Test Description | MATLAB Version  | EEGLAB Version  | MoBILAB Version|  Used the GUI  | Used Code| File Pathway | File Path Char Num |Time Elapsed?| Successful?|
|-----------------|------------------|-----------------|----------------|----------------|----------|--------------|--------|------|-|
|  Full TIMES Pathway | 9.11 (R2021b) | 2022.0 | 20210924 | No   |  Yes   |  `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  | 89 |  10.2 |Yes  |
|  Symbolic Link TIMES Pathway | 9.11 (R2021b) | 2022.0 | 20210924 | No   |  Yes   |  `C:\Users\lledesma.TIMES\Documents\GitHub\ONR_MBAP\TimesServer\RAW_Data\Mobi\001_Day1_GnG.xdf`  | 104 |  9.6 |Yes  |
    
*Different Versions*
| Test Description | MATLAB Version  | EEGLAB Version  | MoBILAB Version|  Used the GUI  | Used Code| File Pathway | File Path Char Num |Time Elapsed?| Successful?|
|-----------------|------------------|-----------------|----------------|----------------|----------|--------------|--------|------|-|
|  Full TIMES Pathway | 9.11 (R2021b) | 2024.2 | 20210924 | No   |  Yes   |  `C:\Users\lledesma.TIMES\Documents\GitHub\ONR_MBAP\TimesServer\RAW_DATA\MoBI\001_Day1_GnG.xdf`   | 94 |  5.2 |Yes  |
|  Full TIMES Pathway | 24.2 (R2024b) | 2022.0 | 20210924 | No   |  Yes   |  `C:\Users\lledesma.TIMES\Documents\GitHub\ONR_MBAP\TimesServer\RAW_DATA\MoBI\001_Day1_GnG.xdf`   | 94 |  9.9  | No  |


### Error Messages


| Failed to Load Objects|
|-----------------------|
|<img width="287" alt="Screenshot 2024-11-22 at 1 47 47 PM" src="https://github.com/user-attachments/assets/ad4f0b54-38f5-4d46-bfd8-6f73b1b12934">|

|Failed to Load Streams|
|----------------------|
| <img width="372" alt="Screenshot 2024-11-22 at 2 08 11 PM" src="https://github.com/user-attachments/assets/e14e8711-21f5-4b32-8de2-4565678ab2d5"> |


## Saving Streams Into Other Objects

- Currently, the code is always saving the different streams into 'mobilab.allStreams'. We will now test if these streams can be saved in other objects and if code that follows will function with these changes

| Test Description | MATLAB Version  | EEGLAB Version  | MoBILAB Version| File Pathway | File Path Char Num |Time Elapsed?| Successful?|
|-----------------|------------------|-----------------|----------------|----------------|-------------------|--------------|--------|
| Saving Streams into Another Object    |    9.11 (R2021b)   |  2024.2    | 20210924   |   `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`   |   93   |   3.6   |  Yes    |
| Merging EEG and Markers from Other Object    |    9.11 (R2021b)   |  2024.2    | 20210924   |   `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`   |   93   |   -  |  Yes    |

# Part 4: Running MoBI Functions in Parallel

## Code to run MobiLab

*Recruiting workers*

```
% Obtain the number of available cores
numCores = feature('numcores');
disp(['Number of available cores: ', num2str(numCores)]);

% Start the recruting these cores
parpool(numCores); % Start a pool with 12 workers
```

*The parfor*
```
tic
parfor ii = 1:3 %1:length(NeedProcessing)
    try
        % Extract current file
        current_file = NeedProcessing{ii};

        % Create file and folder names using fullfile
        File_Name = append(XDF_pathway, current_file, '.xdf');
        MoBI_Folder = append(XDF_pathway, current_file, '_MoBI');

        % Load the streams
        empty_list = dataSourceXDF(File_Name, MoBI_Folder);
        
        if isempty(empty_list)
            disp(['No streams found for file: ', current_file]);
        end

        % Create empty numeric arrays for stream numbers
        actiStreamNum = [];
        markerStreamNum = [];
        
        % Identify streams
        loadedStreamsNum = length(empty_list.item);
        for iii = 1:loadedStreamsNum
            Stream = empty_list.item(iii);
            StreamName = Stream{1}.name;
            
            if contains(StreamName, "acti")
                actiStreamNum = iii;
            elseif contains(StreamName, "marker")
                markerStreamNum = iii;
            end
        end
        
        % Only export if both streams are present
        if isempty(actiStreamNum) || isempty(markerStreamNum)
            disp(['Missing streams for file: ', current_file]);
        else
            empty_list.export2eeglab(actiStreamNum, markerStreamNum);
            Save_Pathway = append(save_pathway, current_file, ".txt");
            pop_expevents(EEG, Save_Pathway, 'samples');
        end

    catch ME
        % Handle the error
        disp(['Error in iteration ', num2str(ii), ': ', ME.message]);
        disp(getReport(ME, 'extended'));
    end
end
toc
```

## Running MoBILab in Parallale

- Without creating an event list text file. 

| File Num | MATLAB Version | EEGLAB Version | MoBILAB Version| File Pathway | File Path Char Num |Method| Cores |  Time Elapsed?  | Time Per File? |Successful?|
|----------|---------------|-----------------|----------------|--------------|--------------------|------|-------|---------|---|-------|
| 3        | 9.11 (R2021b) |  2024.2         | 20210924       |  `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  |  93  | Serial   | -  |38 min  | 12.7 min |  Yes    |
| 3        | 9.11 (R2021b) |  2024.2         | 20210924       |  `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  |  93  | Parallel   | 12  | 17.45 min  | 5.8 min  | Yes    |
| 10        | 9.11 (R2021b) |  2024.2         | 20210924       |  `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  |  93  | Parallel   | 12  |  24.7 min   |  2.47 min   | Yes |
| 20        | 9.11 (R2021b) |  2024.2         | 20210924       |  `\\files.times.uh.edu\labs\Grigorenko_ONR-MPAB\Data\RAW_DATA\MoBI\001_Day1_GnG.xdf`  |  93  | Parallel   | 12  |  42.5 min   |  2.2 min   | Yes |


# Part 5: Exporting Events (Markers)

### Exporting Events (Markers)

- After running the two MoBI Lab functions, we can export the marker information embedded into the EEG as a text file, which will then be re-merged to an EEG file that contains all channels... It seems pretty inefficient but it is the best we have right now.  

|Exporting Markers Information|
|-----|
|![Screenshot 2024-11-21 at 4 59 24 PM](https://github.com/user-attachments/assets/d8f49c6f-aa8e-4fa6-8515-e187ed389ff3)|


### Viewing Marker Information

- Opening the .txt file with the marker information will show you 6 columns with values not exactly aligned under its respective variable. There is information on the latency of the markers and a description of what the marker is (except for the ones that are a combination of letters and numbers).

| Inside a Marker Text File|
|---------|
| ![Screenshot 2024-11-21 at 5 13 04 PM](https://github.com/user-attachments/assets/50ddf681-e336-4704-a50e-01c0dee2e242)|

## Testing with code

- The current code to do this from 'eegh' is below and it **doest not** work with parallel processing. 

```
pop_expevents(EEG, Save_Pathway, 'samples');
```

- Thus we will need to figure out how to make it so- because running this serially will complicate things and make the code take much longer than is practical. 