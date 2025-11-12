# Overview
This guide will discuss how we can efficiently save outputs from our preprocessing steps and log what transformations were done and in what order. When we clean the EEG data, we can surely produce plots that visually show how the data was cleaned, but it would also be very beneficial to have an excel sheet where we see exactly what happened to someone's EEG data at each step. Thus, here we will be covering two custom functions that do just that can help us create this table:

- `ft_inittracker()` 
- `ft_logstep()`

## Introduction to `ft_inittracker()`
- This function basically generates `.cfg.preproc`, a structure,  within a FieldTrip 'data' object. This structure is then populated with the fields: `.history`, `.summary`, `.start`. From these three, the most important are the first two. 
- The `.history` field will keep records of what preprocessing step (and in what order) was used on the EEG data throughout the pipeline. This will also include information about the configuration parameters used to run the function, which is very useful. Additionally, it will have a `.stats` field which will represent function specific outputs about the data (ex: number of channels interpolated, number of trials rejected, number of sweat artifacts detected, etc.). 
- The `.summary` field basically has all the information from the `.history.stat` field in one place- making it ideal to extract. It is essentially the convenience field that has information about every output from all used functions. Thus, this will be the field that we will use to create rows, one for each recording, that will be stacked together to create a table showcasing how each EEG recording preprocessing went.   

## Introduction to `ft_logstep()`
- The previous function creates the configuration structure that we need to populate preprocessing outputs into- this function is what introduces that information into it. Thus, each preprocessing function will need to have `ft_logstep` inside- ideally at the very end of the function. This function is what:
- Creates the fields within `.history`
- Copies the information from `.history.stats` over to `.summary` (also modifies field name by introducing order)

# Part 1: Logging Preprocessing Function and Saving the Data

The code below is pretty long- and it is meant to be that way by design. We can essentially break down the code into different components to make it easier to understand.
- The first like 14 lines of code are used to just get everything ready. We are telling MATLAB where our custom functions are so they can later be used, clearing our woking environment before running the code, and specifying a set seed so we can reproduce the same results when rerunning the code.
- Next we specify two vectors that will be used within our for loop that is important- specifically a fake file name and the pathway that we want our processed data + function outputs to be saved.
- The for loop starts by first generating some fake EEG data. We do this by basically creating a matrix from specified parameters that we should understand pretty well by now: fs (sample rate), chanN (channel number), len (trial length in seconds), trials (number of trials) and the total samples is how many samples are within each trial. After the matrix is created we can easily transform it into a FieldTrip data object by using the `ft_convXtoFT()` custom function. After creating the data we can use the `ft_inittracker()` function to generate the configuration structure within it. 
- Now that our fake FieldTrip framework data is created, we can essentially "preprocess" it three times. The quotations indicate that we are actually **not changing the data**. For our purposes, we don't really care- what we really care about is obtaining the function outputs from the preprocessing steps. So we can pretend that the function was applied to the data, modified it, and now we have some output that we want to save, which goes directly into the `.stats` structure. Thus, in the code below we have three regions where a X CODE GOES IN HERE is present, a place holder for real data transformations, followed by the `.stats` structure that will save some function output. We used the `randi()` function to generate random numbers to make it more believable. After the data is "processed" and function outputs are saved using `ft_logstep()` (this is done after every single preprocessing function), we can then save the 'data' object using the `save()` function, which will save this as a .mat file. 
- After the file is saved- this process of simulating EEG, "preprocessing" it, logging the function outputs, and saving the data object is done 4 more times. This is the purpose of the for loop. 

```
% Clear everything
clear
clc

% Set path to function location
% Add path to field trip
addpath 'C:\Users\lledesma\Documents\MATLAB\fieldtrip-20250928' % To run FieldTrip functions
addpath 'C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun' % To run custom FieldTrip functions
addpath 'C:\Users\lledesma\Documents\MATLAB\NoiseTools' % To run NoiseTools toolbox functions

% Add a general path 
addpath(genpath('C:\Users\lledesma\Documents\GitHub\EEG\FieldTripFun') ); % To run ALL custom FieldTrip functions

% Set seed.
rng(157);

% Specify pathway to save the .mat files
save_path = 'C:\Users\lledesma\Desktop\EEG_sim_dat\';

% Generate the names
subjects = {'1', '2', '3', '4', '5'};

% Run for loop to generate EEG data and record function outputs
for ii = 1:length(subjects)
    
    % SIMULATE EEG DATA
    % Get a label for this iteration
    subj = subjects{ii};

    % Specify parameters
    trials = 50; len = 2; chanN = 32; fs = 500;
    TotalSamples = fs * len * trials;
    
    % Create a matrix
    X = randn(chanN, TotalSamples);
    
    % Convert the matrix into FieldTrip data structure
    data = ft_convXtoFT(X);
    
    % Introduce .cfg.preprocess into the data
    data = ft_inittracker(data);

    % Create an object for fake channels labels
    w = ["Fp1" "Fp2" "Cz" "F4" "POz" "F3" "T2"];
    
    % PREPROCESSING: CHANN REMOVAL
    % step_name = function unique ID
    step_name = 'chanremoval';
    
    % The configuration of the function we are using
    cfg = [];
    cfg.detrend.parameter1 = randi(7);
    cfg.detrend.parameter2 = randi(7);
    cfg.detrend.parameter3 = {w(randperm(7, randi(3)))};
    cfg.detrend.log = 'yes';

    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    %%%%%%%% CHAN REMOVAL CODE GOES IN HERE %%%%%%%%
    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    
    % Function output saved as stats structure
    stats = [];
    stats.chanrmv = randi(7); 
    stats.successful = 'yes';
    
    % At the end of the function, we run this ft_logstep on the data 
    data = ft_logstep(data, step_name, cfg, stats);
    
    % PREPROCESSING: TRIAL REJECTION
    % step_name = function unique ID
    step_name = 'trialRejection';
    
    % The configuration of the function we are using
    cfg = [];
    cfg.detrend.parameter1 = randi(7);
    cfg.detrend.parameter2 = randi(7);
    cfg.detrend.log = 'yes';

    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    %%%%%% TRIAL REJECTION CODE GOES IN HERE %%%%%%%
    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    
    % Function output saved as stats structure
    stats = [];
    stats.initTrial = 100;
    stats.rejTrial = randi([0 15]);
    stats.keptTrial = stats.initTrial - stats.rejTrial;
    stats.successful = 'yes';
    
    % At the end of the function, we run this ft_logstep on the data 
    data = ft_logstep(data, step_name, cfg, stats);

    % PREPROCESSING: ICA COMP REJECTION
    % step_name = function unique ID
    step_name = 'compRej';
    
    % The configuration of the function we are using
    cfg = [];
    cfg.detrend.parameter1 = randi(4);
    cfg.detrend.parameter2 = randi(4);
    cfg.detrend.parameter3 = 'method1';
    cfg.detrend.log = 'yes';

    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    %%%% ICA COMP REJECTION CODE GOES IN HERE %%%%%%
    %%%%%%%%%%%%                       %%%%%%%%%%%%%
    
    % Function output saved as stats structure
    stats = [];
    stats.ICAsucc = 'yes';
    stats.CompNum = 32;
    stats.CompRej = randi(4);
    stats.CompRemVar =  append(num2str(randi([77 94])), '%');
    stats.successful = 'yes';
    
    % At the end of the function, we run this ft_logstep on the data 
    data = ft_logstep(data, step_name, cfg, stats);

    % SAVE THE 'data' OBJECT AS A .MAT FILE
    % Set a save pathway
    file_name = append('dat', subj,'.mat');
    full_name = append(save_path, file_name);
    
    % Save the data as a .mat file
    save(full_name, 'data')

end
```

## Visualizing the Configuration Structure

- Below we are viewing the 'data' object of just one subject- or more accurately one recording (in theory a subject could have multiple recordings- in that scenario this would be one of them). As we can see, within `data.cfg.preproc` (which was created by the`ft_inittracker()` custom function) we see the three fields: `.history`, `.summary`, `.start`. We are most interested in the history and summary fields. We can view all at once which steps occurred in the pipeline and in what order running `data.cfg.preproc.history{:}`. We can also directly view what we care about the most, which is all of the function outputs from the pipeline that are stored within `.summary`. 


| `data.cfg.preproc` | `data.cfg.preproc.history` | `data.cfg.preproc.summary` |
|--------------------|----------------------------|----------------------------|
| <img width="361" height="134" alt="Screenshot 2025-11-12 at 4 15 00 PM" src="https://github.com/user-attachments/assets/685af23b-5255-4471-9613-250c7844380a" /> | <img width="384" height="514" alt="Screenshot 2025-11-12 at 4 15 35 PM" src="https://github.com/user-attachments/assets/fa63fcfa-67a6-437c-9b60-1448abd62518" /> | <img width="364" height="201" alt="Screenshot 2025-11-12 at 4 17 13 PM" src="https://github.com/user-attachments/assets/f82e4cbd-e460-4f03-b7e8-d81628344853" /> |

# Part 2: Loading .mat Files and Generating A Preprocessing Output Table

This next section of code can be segmented into three parts.
- The first is initial for loop, where essentially every single .mat file gets loaded in and only the variable names within the `.summary` field are saved. This was done as a quality control measure, to basically get a sense for what the variable names a fully completed EEG file should have and plays a role in the next step.
- The next for loop is again loading in every single .mat file except this time it creates an empty table (one row) that contains all of the unique variable names found from the previous for loop. By doing this, we essentially prevent a common error that occurs when concatenating (combining rows) from vectors of different lengths, aka what we are doing with the `.summary` field names, due to maybe an EEG file crashing mid cleaning and not saving all the required field names. After the empty table is created, then each column gets populated with information of the `.summary` field and this is repeated for every single .mat file. Thus a table is created from the `.summary` information with all the descriptives of the preprocessing pipeline we care for. 
- The last step is saving this table as a .csv file which we can later import into R for further descriptive analysis. 

```
% .mat file directory
file_path = save_path;

% Load in file names
all_files_dir = dir(fullfile(file_path, '*.mat'));
all_files = {all_files_dir.name};

% Load in the .mat file variable names
all_columns = {};
for file = all_files
    try
        % Add pathway to the files
        file = append(file_path,file{:});

        % load in the .mat file
        loaded = load(file, 'data');

        % Check if it has the `.summary` field 
        if isfield(loaded.data.cfg.preproc, 'summary')
            % Get the field names within summary
            cols = fieldnames(loaded.data.cfg.preproc.summary);
            % Save them here- then add next iteration var names
            all_columns = [all_columns; cols];
        end
    catch
        % skip bad files
    end
end




% Create a cell array of all variable names present in the data
all_columns = unique(all_columns);

% Step 3: Build table row by row
fprintf('\n=== BUILDING SUMMARY TABLE ===\n');
summary_table = table();

for file = all_files
    % keep subject strng from file name
    subject = regexprep(file{:}, 'dummy_|\.mat', ''); 
    
    % Create a table will all var names- each cell is NaN
    row_data = repmat({NaN}, 1, length(all_columns));
    row_table = cell2table(row_data, 'VariableNames', all_columns);

    % Add subject information into the table
    row_table.subject = {subject};
    
    % Try to fill real values
    try
         % Add pathway to the files
        file = append(file_path,file{:});

        % load in the .mat file
        loaded = load(file, 'data');

        % Extract the `.summary` information
        summary = loaded.data.cfg.preproc.summary;

        % Extract the field names
        summary_fieldnames = fieldnames(summary)'; % cell array

        % Create a for loop and insert each cell in the summary table
        for col = summary_fieldnames
            name = col{:};
            value = summary.(name);
            
            % Cell handeling
            if iscell(value)
                row_table.(name) = {strjoin(value, ',')};
            % Integer handeling
            elseif isnumeric(value) && numel(value) > 1
                row_table.(name) = {mat2str(value)};
            % Other
            else
                row_table.(name) = {value};
            end
        end
    catch
        % keep NaN if failed
    end
    % Expand the row of the summary table each iteration 
    summary_table = [summary_table; row_table];
end

% Print summary table
summary_table

% Save table
T_filename = 'table.csv';
T_full_name = fullfile(file_path, T_filename);
writetable(summary_table, T_full_name)
```

| Produced Preprocessing Output Table (Partial) |
|-----------------------------------------------|
| <img width="943" height="262" alt="Screenshot 2025-11-12 at 4 23 01 PM" src="https://github.com/user-attachments/assets/011de9c8-3172-4dab-b680-fb617c8882fd" /> |