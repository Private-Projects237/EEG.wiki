# Overview

This will take the knowledge from the other two FFT wikipages to run FFT on EEG data in a correct manner. 

# 1. Prerequisites

The EEG data must be cleaned and segmented. You must also understand the structure of the 3-dimensional array in which the data is now saved as. This structure contains matrices, one for each segment, that has the amplitude of the EEG signal across time for each segment. In this example the EEG data will contain:

- 62 channels
- Signal amplitudes for 4 seconds
- 44 trials/segments

The signal amplitudes for 4 seconds will be the size of 62 x sampling rate * 4 seconds = 62 x 250 * 4 = 62 x 1000. Therefore, we can think of this data as a rectangle with a height of 62 a width of 1000 and there are 44 of them in total. Below is a visualization of a simplified version of this.

![3 dimensional array](https://github.com/user-attachments/assets/f0320062-574e-40ee-8a3e-97f3954e2ac3)

In terms of indexing this type of data, if the structure was saved as the object `A`, then we would use the `( )` along with `,` to index the data `A(:,:,:)`. For example, if I wanted all of the amplitudes for all channels for the first 4 second segment, I would type in `A(:,:,1)`.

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
Now that the correct dimensions have been confirmed, we can plot the brain activity of **a single channel** from the first segment.

```
xn = A(1,:,1);
plot(xn)
```

![Plotting_firstSegment](https://github.com/user-attachments/assets/566d24f9-c8a4-4e78-ba21-136e71495940)

# 3. Running FFT

Now we can run FFT and plot the outcome of it. It should follow something similar to what we found when we created our own sinusoid waves: [Running FFT on a sinusoid wave to obtain power](https://github.com/Private-Projects237/EEG/wiki/FFT-in-MATLAB-Calculating-Power-(dB))

```
xn = A(1,:,1);
Y = fft(xn);
plot(Y)
```
![Plotting_firstSegmentFFT](https://github.com/user-attachments/assets/7c92d695-36e1-48b7-88c9-16f8b7a921db)

Now we can plot it after taking the absolute power to remove the imaginary numbers.

```
xn = A(1,:,1);
Y = fft(xn);
plot(abs(Y))
```
![Plotting_firstSegmentFFT_ABS](https://github.com/user-attachments/assets/8b50563a-53b4-4bc2-a8fb-273e6c15387a)

This plot is better but has some redundancies. We only need the first half or first window of this information.

```
xn = A(1,:,1);
Y = fft(xn);
xk= abs(Y);
plot(xk(1:N/2+1));

```
![Plotting_firstSegmentFFT_ABS_firstHalf](https://github.com/user-attachments/assets/a7e13b23-9881-463d-9e6e-247a9b596cb8)


#### Option 1: Calculating Amplitude

```
xk = abs(fft(xn))/N; % Two-sided amplitude
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1) % Double values except for DC and Nyuist

plot(xk)
grid on
title("Amplitude Using FFT")
ylabel("Amplitude")
```

![Plotting_firstSegmentFFT_ABS_firstHalf_Amplitude](https://github.com/user-attachments/assets/7326e7ee-6d2d-41b4-98bf-50c76c89c0d5)

