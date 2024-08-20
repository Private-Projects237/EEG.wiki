# Overview

This will take the knowledge from the other two FFT wikipages to run FFT on EEG data in a correct manner. 

# 1. Prerequisites

The EEG data must be cleaned and segmented. You must also understand the structure of the 3-dimensional array in which the data is now saved as. This structure contains matrices, one for each segment, that has the amplitude of the EEG signal across time for each segment. In this example the EEG data will contain:

- 62 channels
- Signal amplitudes for 4 seconds
- 44 trials/segments

The signal amplitudes for 4 seconds will be the size of 62 x sampling rate * 4 seconds = 62 x 250 * 4 = 62 x 1000. Therefore, we can think of this data as a rectangle with a height of 62 a width of 1000 and there are 44 of them in total. Below is a visualization of a simplified version of this.

![3 dimensional array](https://github.com/user-attachments/assets/f0320062-574e-40ee-8a3e-97f3954e2ac3)

In terms of indexing this type of data, if the structure was saved as the object `A`, then we would use the `( )` along with `,` to index the data `A(:,:,:)`. For example, if I wanted all of the amplitudes for all channels for the first 4 second segment, I would type in `A(:,:,1)`. However, when we FFT a signal, we only want to do it to one signal at a time (I think), so instead we will index the data with `A(1,:,1)`, which will call forward the data of the first channel in the first segment. We will save this into the object `xn`.

# 2. Visualizing the first segment

Let's first visualize the first segment of EEG data. We can save the EEG data into the object `A`. We chose A to stand for amplitudes of the EEG signals. 

```
A = EEG.data;
A = double(A);
```

We can use the `size()` function to first confirm the dimensions of the data. For each EEG segment, there should be 62 rows (representing channels) and 1000 data points (representing sampling rate * 4 seconds).

```
size(A,1)
size(A,2)
size(A,3)
``` 

These are additional objects to create which will become important later. `fs` is common notation for the sampling rate and `N` is for the number of samples in a segment signal. The `freq` will be the x-axis of plots in Hz. 

```
fs = EEG.srate;

Channel_Num = size(A,1);
N = size(A,2);
Segment_Num = size(A,3);

freq = 0:fs/N:fs-1/fs;
```


Now that the correct dimensions have been confirmed, we can plot the brain activity of **a single channel** from the first segment. We will save all signals that we want to run through FFT as `xn`.

```
xn = A(1,:,1);
plot(xn)
```

![Plotting_firstSegment_Channel](https://github.com/user-attachments/assets/40c7b803-7198-48de-9c8f-4c5ee7725885)


# 3. Running FFT

Now we can run FFT and plot the outcome of it. It should follow something similar to what we found when we created our own sinusoid waves: [Running FFT on a sinusoid wave to obtain power](https://github.com/Private-Projects237/EEG/wiki/FFT-in-MATLAB-Calculating-Power-(dB))

```
xn = A(1,:,1);
Y = fft(xn);
plot(Y)
```

![Plotting_firstSegment_ChannelFFT](https://github.com/user-attachments/assets/dfd083aa-dde9-4ad1-8c69-40ba3a8150b7)

Now we can plot it after taking the absolute power to remove the imaginary numbers.

```
xn = A(1,:,1);
Y = fft(xn);
plot(abs(Y))
```

![Plotting_firstSegment_ChannelFFT_ABS](https://github.com/user-attachments/assets/e6849bf5-40ff-4e58-b836-c8e1d5aa096a)

This plot is better but has some redundancies. We only need the first half or first window of this information. Additionally we want to add a one at the end, thus we are getting the first half of the data + 1 (More information look up keeping Nyquist frequency in ChatGPT). 

```
xn = A(1,:,1);
Y = fft(xn);
xk= abs(Y);
plot(xk(1:N/2+1));

```

![Plotting_firstSegment_ChannelFFT_ABS_firstHalf](https://github.com/user-attachments/assets/a97185b0-9f2c-4e92-88e9-6d34a1fc4f17)

#### Option 1: Calculating Amplitude

```
xk = abs(fft(xn))/N; % Two-sided amplitude
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1) % Double values except for DC and Nyquist

plot(xk)
grid on
title("Amplitude Using FFT")
ylabel("Amplitude")
```

![Plotting_firstSegment_ChannelFFT_ABS_firstHalf_Amplitude](https://github.com/user-attachments/assets/8c4acb44-7770-4139-93ba-f51e01ef4278)

#### Option 2: Calculating Power

```
xk = (1/N^2)*abs(fft(xn)).^2; % Two-sided power
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1) % Double values except for DC and Nyquist

figure
plot(freq(1:N/2+1), xk, 'LineWidth',3)
grid on
title("Power Using FFT")
xlabel("Frequency (Hz)")
ylabel("Power")

```

![Plotting_firstSegment_ChannelFFT_ABS_firstHalf_Power](https://github.com/user-attachments/assets/ebd2d280-4053-4883-95a5-16e3f2346450)

#### Option 3 (Recommended). Calculating Power (dB)

```
xk = (1/N^2)*abs(fft(xn)).^2; % Two-sided power
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1) % Double values except for DC and Nyquist

figure
plot(freq(1:N/2+1), pow2db(xk), 'LineWidth',3)
grid on
title("Power Using FFT")
xlabel("Frequency (Hz)")
ylabel("Power (dB)")
```

![Plotting_firstSegment_ChannelFFT_ABS_firstHalf_Power(dB)](https://github.com/user-attachments/assets/98ab7b05-9161-45c7-84aa-0ce8104f86fa)


We can rewrite the code from above to the following so that the data can be transformed into dB without using an argument available only for plots. This is how the data will be transformed in the for loops of the actual script running FFT on EEG data. 

```
xk = (1/N^2)*abs(fft(xn)).^2; % Two-sided power
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1); % Double values except for DC and Nyquist
    
% Convert power to dB
xk_dB = 10 * log10(xk);

figure
plot(freq(1:N/2+1), xk_dB, 'LineWidth',3)
grid on
title("Power Using FFT")
xlabel("Frequency (Hz)")
ylabel("Power (dB)")
``` 

![Plotting_firstSegment_ChannelFFT_ABS_firstHalf_Power(dB)2](https://github.com/user-attachments/assets/2a8a6f5a-b2d3-496d-9763-f088b20f81dc)


