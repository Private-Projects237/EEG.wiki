# Overview

The goal of this page is to explain what the process of running FFT on signal data look like in MATLAB. 

# Part 1: Running FFT on a simple sinusoid wave (Ignoring Amplitude/Power)

The information for this section is based on the following MATLAB video after 16:25: 
- [Understanding the Discrete Fourier Transform and the FFT](https://www.youtube.com/watch?v=QmgJmh2I3Fw)

## Creating a 3 Hz sinusoid wave

The code below is creating a vector that represents time (t) in 1 second (this is fixed). This time vector contains 40 values (because of the value N that represents the length of the signal), and each value will **eventually** represent the amplitude of a sinusoid wave during a specific point in time. As of right now these values do not represent that. Instead, they represent time in seconds from 0 all the way to 1 (or a value close to 1). This value increases by T, which is just the sampling frequency divided from 1. The reason `(0:N-1)` is present below in the creation of t is because we need to: 

1. start the time vector at 0 and
2. have it end at the value 40 (N)

Since starting at 0 adds an additional value to this new vector (t), we remove the last value of N to keep t the same size as N.  

```
fs = 40;            % Sampling frequency
T = 1/fs;           % Sampling period
N = 40;             % Length of signal
t = (0:N-1)* T';    % Time Vector
```
![Screenshot 2024-08-18 at 12 32 18 PM](https://github.com/user-attachments/assets/def8ee9b-3ac8-4f82-bb80-e1b8fe87eac6)

Now that we have created t, we need to populate it with information from a sinusoid. To create this wave there is notation to memorize that will be placed below. The sinusoid wave (signal) is created by taking the desired Amplitude and multiplying it by sine of a wave that contains the following information: 

![Screenshot 2024-08-18 at 12 24 23 PM](https://github.com/user-attachments/assets/0d0b9b84-1abc-48f0-a427-24d6dda4614d)

With this in mind, we can create a 3 Hz wave (with a default amplitude of 1) by taking 2 and multiplying it by pi (this is standard for all sinusoids) and then multiplying that by 3 (transforms it into a 3 Hz wave). This value sin(2*pi*3) will then be multiplied to each value of t (representing a point in time between 0 and 1) to create a new vector (Xn) where we can obtain the amplitude of the sinusoid wave depending on a specific point in time. 

```
Xn = sin(2*pi*3*t);   % 3 Hz signal

```

Below we can see the created vector and see that the sinusoid wave is limited to an amplitude of +/- 1 because we did not assign any to it in the code. 

![Screenshot 2024-08-18 at 12 33 35 PM](https://github.com/user-attachments/assets/15450744-7974-46cb-9d95-0a76140a0241)

Now using MATLAB functions we can graph what this vector looks like. Since it is a 3 Hz wave, we expect it to have 3 oscillations in a 1 second time span. Just as mentioned, we also expect the range in the plot to be within +/- 1. 

```
plot(t, Xn, '.-', 'MarkerSize', 20);
title('Signal')
xlabel('t')
ylabel('Xn(t)')
```

![Screenshot 2024-08-18 at 12 05 34 PM](https://github.com/user-attachments/assets/636548d5-4501-45f3-beb9-17ee3d9236a4)

## Running FFT on a 3 Hz wave

MATLAB contains the `fft()` function that will run FFT on the signal. It might be tempting to just run it and call it a day but we need to transform the output several times before we can get it in a format we want. Below we will post side by side what plotting FFT after different transformations looks like. We can plot by using either the `plot()` or `stem()` function, since the latter is traditionally used to plot time-series data, that is what we will be using. 

Save the output of FFT on Xn as Y.

```
Y = fft(Xn);
```

#### 1. FFT(Xn)            

- Runs FFT on Xn, shows the output as both real and imaginary numbers. 

```
figure
stem(Y)
title("FFT on Xn")
```
![Screenshot 2024-08-18 at 12 52 36 PM](https://github.com/user-attachments/assets/f46de671-c9e6-4216-8ea2-9914cc801dcd)

#### 2. abs(FFT(Xn))

- Takes the absolute value of the FFT on Xn output to remove all of the imaginary numbers. However, we now have redundancy in the data.  

```
stem(abs(Y));
title("Absolute Value of FFT on Xn")
```
![Screenshot 2024-08-18 at 12 53 11 PM](https://github.com/user-attachments/assets/8509c406-2b07-4b8e-b0d7-c0d83914ee62)

#### 3. abs(Y(1:(N/2)+1))

- Solve the issue of the redundancy by saving only the first half of the data. 

```
stem(abs(Y(1:(N/2)+1)));
title("One-Sided Absolute Value of FFt on Xn");
```

![Screenshot 2024-08-18 at 12 53 21 PM](https://github.com/user-attachments/assets/a261b37b-950a-4600-a026-4d365695829d)

#### 4. (freq, abs(Y(1:(N/2)+1)))

- Adds more value to the graph by correctly labeling the frequency (Hz) on X-axis. However, the actual Y-value in this graph is not to scale. Thus, we can determine that this is a 3 Hz wave but we do not know for certain its power!

```
k = 0:N/2;
freq = k*fs/N;

figure
stem(freq, abs(Y(1:(N/2)+1)));
title("One-Sided Absolute Value of FFT of Xn");
xlabel("Frequency (Hz)")
```
![Screenshot 2024-08-18 at 12 56 14 PM](https://github.com/user-attachments/assets/526e071f-cc66-44e3-a717-ce4ccba590ff)

# Part 2: Running FFT on a sinusoid wave to obtain power

To be continued with: 
- [Understanding Power Spectral Density and the Power Spectrum](https://www.youtube.com/watch?v=pfjiwxhqd1M)


Let's first start by creating a new sinusoid wave using the same rule as above. We will again create this in MATLAB. First we will assign `fs` which traditionally is the sampling frequency. `t` is the time vector and in this notation the '0' represents the starting point of zero, the '1/fs' represents the unit of increment increase (or decrease) and the '5-1/fs' represents the stoping value. The ':' in between these values gives each one the respective role. The `freq` object is also vector that is the same length as `t`. This variable also starts at '0' but goes up in increments of 'fs/length' and ends in the value 'fs-1/fs'.

Now then what do these values mean? For `t`, it is a vector that starts at 0 and increases by 0.002 until it reaches 4.998 (which takes 2,500 values). `freq` also starts at 0 and increases by 0.2 until it reaches the value 499.998. Therefore, both of these vectors are similar to each other except `freq` has the same values x 100 (kinda). 



```
fs = 500
t = 0:1/fs:5-1/fs;
freq = 0:fs/length(t):fs-1/fs;
A = [1 4];       % Amplitude
f = [100; 110];  % Frequency
```