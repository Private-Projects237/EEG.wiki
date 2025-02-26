# Overview

The goal of this wiki page is to show the correct code to run FFT and Welch Method on signal data that can then be used as a template for resting-state EEG data. We are doing it this way since creating a signal with the parameters we intended (ground truth) will help us know for certain if the outputs of the code are doing as intended- thus making the interpretation of rsEEG data much more accurate than assuming the code is doing what we think it is doing.

### Three Functions

Three functions were created to help us understand what is occurring during static spectral analysis. 

- **creatSig2()**: This function creates a simple signal made up of several sine waves. This signal will function as our ground truth. It will be a **matrix of data (3D)** where each row will function as a channel and will be redundant. Information across trials will also be redundant. The function requires 11 parameters for it to work:

| Parameter | Description |
|-----------|-------------|
|chanNum    | # of channels you want in your data |
|srate      | The sampling rate used for creating the signal |
|sigL       | The length of the signal in seconds |
|trialNum   | The number of trials you want for each channel |
|sinNum     | The number of sine waves that make up the final signal |
|fzStart    | The smallest possible frequency |
|fzStop     | The largest possible frequency |
|seed       | Seed number  |
|noise      | A magnitude of noise introduced into the signal |
|fig        | Do you want a figure displayed |
|chan2use   | Which channel will be plotted |

- **fftx2()**: This function will take in a signal (3D matrix) and will calculate the **amplitude** and **power** for each trial and then average them together- thus producing the average amplitude and power across all trials for each channel. It does this through fast Fourier transform (`fft`). A plot can also be showed that presents the amplitude and power spectrum for a specified channel. This function requires 5 parameters:

| Parameter | Description |
|-----------|-------------|
|signal     | The 3D Signal (EEG data) |
|srate      | The sampling rate of the signal |
|fig        | Do you want a figure displayed |
|xmax       | Max frequency to be plotted |
|chan2use   | Which channel will be plotted |

- **welchx2()**: This function will take in a signal (3D matrix) and will calculate the **amplitude** and **power** from all trials being **concatenated together**- thus producing the amplitude and power across one long signal for each channel. It does this using **Welch's method**. A plot can also be showed that presents the amplitude and power spectrum for a specified channel. This function requires 7 parameters:

| Parameter | Description |
|-----------|-------------|
|signal     | The 3D Signal (EEG data) |
|srate      | The sampling rate of the signal |
|winsec     | Length in seconds of time window |
|nOverlap_per| Overlap % |
|fig        | Do you want a figure displayed |
|xmax       | Max frequency to be plotted |
|chan2use   | Which channel will be plotted |


## Example 1: Generating a good signal 

To use these functions we need to have them downloaded from the **EEG Github Repository**. Once so, add the pathway to where the functions are on your local computer.

```
% Set pathway
EEGFUN_Path = '/Users/leandroledesma/Documents/Github/EEG';
addpath(EEGFUN_Path)
```

Next let's create a signal, here we will specify the parameters. For this example we want a signal with 64 channels, 120 seconds of EEG recording per trial at a 500 sampling rate. We specified 25 trials and then mentioned the features we want our signal to have such as it being comprised of 5 frequencies, they are going to be on the lower end, and we want some noise in the data. Additionally we specified we wanted to plot the signal we created. We will refer to this as a **good signal** because the sampling rate is decent, there is 120 seconds of data (120 * 500 = 60000 **time points**).

```
% Set parameters
chanNum = 64;
srate = 500;
sigL = 120;
trialNum = 25;
sinNum = 5;
fzStart = 3;
fzStop = 15;
seed = 123;
noise = 3;
fig = "Yes"; 
chan2use = 1; 

% Use the creatSig2 custom made function
nsStr = creatSig2(chanNum, srate, sigL, trialNum, sinNum, fzStart, fzStop , noise, fig, chan2use, seed)
signal = nsStr.Signal;
```

Next we are going to specify some more parameters to get the fft to work. We basically want to set up a couple of them related to the plots. The produced plot will give us an idea of what the frequencies and amplitudes of our signal look like. 

```
% Set fft parameters
fig = "Yes";
xmax = fzStop + 3;

% Use another custom made function to obtain fft info
fft_info = fftx2(signal, srate, "Yes", xmax, chan2use)
```

Then we do the same approach with Welch's method. There are two parameters that need to be addressed for this to work. We need to specify how long we want the time windows to be in seconds (`winsec`) and we need to report what percentage of overlap we want among the time windows (`nOverlap_per`). The rest are parameters related to the plots. Just like above, the plots will give us an idea of what the frequencies and amplitudes of our signal look like and make the signal look smooth too. 

```
% Set welch parameters
winsec = 4; 
nOverlap_per = 50;

% Use another custum made function to obtain Welch's method info
welch_info = welchx2(signal, srate, winsec, nOverlap_per, fig, xmax, chan2use)
```

Starting with the created signal, we get a plot that shows that the signal looks across its full length followed by the oscillation patterns in one second. More meaningful is the information that is produced as a structure that is present on the right side. Here we can see the ground truth, the frequencies that make up the signal, their amplitudes, and some other descriptions about the signal like the sampling rate and its length. 

| Created Signal | Numeric Output of Created Signal |
|----------------|---------------------------------------|
| <img width="554" alt="Screenshot 2025-02-25 at 12 49 53 PM" src="https://github.com/user-attachments/assets/751df7cf-9b0a-4907-9c70-e933fc71607b" /> |  <img width="332" alt="Screenshot 2025-02-25 at 12 50 19 PM" src="https://github.com/user-attachments/assets/1d10c8a0-8b9a-462e-b77f-cf23e58dc348" />|

Here is where we get to the good stuff! On the left we have the output from using `fftx2()`. Basically, fft is done on every trial of the EEG signal and then those amplitudes get averaged together to produce the graph. We see that the amplitudes produce are the same as those of the ground truth. On the right side we have the output from using `welchx2()`. This approach does not segment the data- instead if there are trials it concatenates them to create a 2D matrix. It also produces the amplitude and power of a signal like `fftx2()` but at a poorer **frequency resolution**. This should not matter too much however especially since `welchx2()` can handle **non-stationary** data much better than `fftx2`. 

| `fftx2()` Plot Output | `welchx2()` Plot Output |
|-----------------------|-------------------------|
|  <img width="557" alt="Screenshot 2025-02-25 at 2 20 16 PM" src="https://github.com/user-attachments/assets/e4f6cf5b-862d-47e0-bb26-90a8cc66a466" /> |  <img width="557" alt="Screenshot 2025-02-25 at 2 22 10 PM" src="https://github.com/user-attachments/assets/43d71617-090f-49dc-bcee-7492d7804dcb" /> |

Along with the plot output we also have access to much more information such as the **amplitude**, **power**, **frequency vector** and descriptives of the data such as the length of the signal and some notes. The output for `welch2x()` also contains the number of time windows used and the percentage of overlap- these values are crucial since they affect how well the **frequency resolution** is. 

| `fftx2()` Output | `welchx2()` Output |
|------------------|--------------------|
|  <img width="454" alt="Screenshot 2025-02-25 at 2 58 16 PM" src="https://github.com/user-attachments/assets/0efd236b-1c70-4145-8355-9275d482a719" /> |  <img width="434" alt="Screenshot 2025-02-25 at 3 03 24 PM" src="https://github.com/user-attachments/assets/c5d8864f-9af0-43cc-ab50-5239d529f80b" /> |


## Example 2: Generating a short signal 

Here we will generate a **short signal** to see how that will affect the **frequency resolution** of both approaches. We will do this by reducing the sampling rate to 250 and a trial signal length of 5 seconds with 4 trials- thus a total signal length of 20 seconds. To make matters more interesting, let's allow there to be sine waves to make the signal and their frequencies can range between 3 and 45 Hz. This information gets processes very quickly since it is so short. 

```
% Set parameters
chanNum = 64;
srate = 250;
sigL = 5;
trialNum = 4;
sinNum = 5;
fzStart = 3;
fzStop = 45;
seed = 123;
noise = 3;
fig = "Yes"; 
chan2use = 1; 

% Use custom made function to create a signal - Part 2
nsStr = creatSig2(chanNum, srate, sigL, trialNum, sinNum, fzStart, fzStop , noise, fig, chan2use, seed)
signal = nsStr.Signal;
```

Here we can see what our signal looks like. We can confirm both from the plot that **each segment** is 5 seconds long. The signal itself is the number of segments times the number of trials which equals 20 seconds of full recording. 

| Created Signal | Numeric Output of Created Signal |
|----------------|---------------------------------------|
| <img width="555" alt="Screenshot 2025-02-25 at 3 16 50 PM" src="https://github.com/user-attachments/assets/fc9a673e-84de-4d62-b63e-9813d47fe002" /> | <img width="336" alt="Screenshot 2025-02-25 at 3 11 28 PM" src="https://github.com/user-attachments/assets/9286964b-e959-4da1-82c1-f3ae4fc0965e" /> |


Next we run the same code as above to calculate the frequencies and their amplitude from the signal we generated. 

```
% Set fft parameters
fig = "Yes";
xmax = fzStop + 3;

% Use another custom made function to obtain fft info
fft_info = fftx2(signal, srate, "Yes", xmax, chan2use)


% Set welch parameters
winsec = 4; 
nOverlap_per = 50;

% Use another custum made function to obtain Welch's method info
welch_info = welchx2(signal, srate, winsec, nOverlap_per, fig, xmax, chan2use)
```

I am very surprised that the plots came out much better than I was anticipating. It looks like both `fft2x()` and `welchx2()` were robust enough to work on this short signal with the parameters that were chosen. However, I doubt this would be the case if we changed the `winsec` or `nOverlap_per` inputs. 

| `fftx2()` Plot Output | `welchx2()` Plot Output |
|-----------------------|-------------------------|
| <img width="555" alt="Screenshot 2025-02-25 at 3 20 30 PM" src="https://github.com/user-attachments/assets/9225a5fb-da7d-45e3-8def-e1cf2b8c10df" /> |  <img width="555" alt="Screenshot 2025-02-25 at 3 20 46 PM" src="https://github.com/user-attachments/assets/929fbeb2-fa2d-4c4c-b8f1-dcb1a70faa2c" /> |

In terms of their outputs, it looks like 32 time windows worked pretty well for `welchx2()`.

| `fftx2()` Output | `welchx2()` Output |
|------------------|--------------------|
|<img width="521" alt="Screenshot 2025-02-25 at 3 23 11 PM" src="https://github.com/user-attachments/assets/27e2194e-2c24-4faf-8607-1d0e17110149" />  | <img width="521" alt="Screenshot 2025-02-25 at 3 23 23 PM" src="https://github.com/user-attachments/assets/da191a44-3a5b-464b-b67c-8ab8c08f7cb7" /> |

## Example 3: Generating a noisy signal 

We will now generate a signal with considerable amount of noise in it. We will use the same arguments as in **example 1** but change the noise to 10. 

```
% Set parameters
chanNum = 64;
srate = 500;
sigL = 120;
trialNum = 25;
sinNum = 5;
fzStart = 3;
fzStop = 15;
seed = 123;
noise = 10;
fig = "Yes"; 
chan2use = 1; 

% Use custom made function to create a signal - Part 2
nsStr = creatSig2(chanNum, srate, sigL, trialNum, sinNum, fzStart, fzStop , noise, fig, chan2use, seed)
signal = nsStr.Signal;
```
The signal below is much more difficult to decipher than its counterpart in example 1. Notice that introducing noise into the signal in no way influenced with the output.  

| Created Noisy Signal | Numeric Output of Created Noisy Signal |
|----------------------|----------------------------------------|
| <img width="549" alt="Screenshot 2025-02-25 at 4 42 35 PM" src="https://github.com/user-attachments/assets/81952f07-2a68-4261-af5c-3a2e09caa6ce" /> |  <img width="397" alt="Screenshot 2025-02-25 at 4 44 04 PM" src="https://github.com/user-attachments/assets/81499986-47bd-46cc-a5a4-a41be3d2249c" /> |

Next we will run the same lines of code as before and see how this affects the output of `fftx2()` and `welchx2()`.

```
% Set fft parameters
fig = "Yes";
xmax = fzStop + 3;

% Use another custom made function to obtain fft info
fft_info = fftx2(signal, srate, "Yes", xmax, chan2use)


% Set welch parameters
winsec = 4; 
nOverlap_per = 50;

% Use another custum made function to obtain Welch's method info
welch_info = welchx2(signal, srate, winsec, nOverlap_per, fig, xmax, chan2use)
```







 
