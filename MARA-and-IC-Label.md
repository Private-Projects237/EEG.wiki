# Overview

Here are some code snippets you can use when you want to use either IC Label or MARA- I prefer the latter


## IC Label

- This script runs ICA followed by IC Label. We can then identify eye and muscle components, reject them, and then keep track of the number of artifact components removed. 

```
% Run ICA
EEG = pop_runica(EEG, 'icatype', 'runica', 'extended',1,'pca',PCA_number,'interrupt','on');
[ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 5,'setname','ICA-weights','gui','off');

% Load IC Label
EEG = pop_iclabel(EEG, 'default');

% Identify eye and muscle components
eye_components = find(EEG.etc.ic_classification.ICLabel.classifications(:, 3) > 0.8);
muscle_components = find(EEG.etc.ic_classification.ICLabel.classifications(:, 2) > 0.8);

% Save this information in an object 
RejectedEyeComponentNum = length(eye_components);
RejectedMuscleComponentNum = length(muscle_components);

% Combine eye and muscle component
components_to_reject = unique([eye_components; muscle_components]);

% Remove eye components 
EEG = pop_subcomp(EEG, components_to_reject, 0);
[ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 6,'setname','Removed Eye Components','gui','off');

% Convert components_to_reject into a string variable
CompRejsStr = sprintf('%g, ', components_to_reject); % Create a comma-separated string
CompRejsStr(end-1:end) = []; % Remove the trailing comma and space
```

## MARA

- This script just removes artifacts in general, not really sure what artifacts it is identifying, we can also modify the threshold to consider a component and artifact, which below is at 50%. 

```
% Run ICA
EEG = pop_runica(EEG, 'icatype', 'runica', 'extended',1,'pca',PCA_number,'interrupt','on');
[ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 5,'setname','ICA-weights','gui','off');

% Run MARA
[ALLEEG,EEG,CURRENTSET] = processMARA(ALLEEG,EEG,CURRENTSET)
EEG = eeg_checkset( EEG );
[ALLEEG EEG CURRENTSET] = pop_newset(ALLEEG, EEG, 6,'setname','ran MARA','gui','off');

% Choosing a threshold of 50 probability to identify component as an
% artifact
EEG.reject.gcompreject = zeros(size(EEG.reject.gcompreject)); 
EEG.reject.gcompreject(EEG.reject.MARAinfo.posterior_artefactprob > 0.50) = 1;

% Record number of components flagged for rejection
Rejected_Component = find(EEG.reject.gcompreject == 1);
RejectedComponentNum = length(Rejected_Component);

```