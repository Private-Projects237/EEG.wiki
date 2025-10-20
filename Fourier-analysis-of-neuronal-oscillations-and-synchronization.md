# Overview

The following wikipage will be discussing information for FieldTrips guide called [Fourier analysis of neuronal oscillations and synchronizations](https://www.fieldtriptoolbox.org/example/spectral/fourier/). This guide covers very surface level information about the fast Fourier Transform, which is done with the `fft()` function. There is emphasis on how to generate a sine or cosine wave, how to transform this information into the frequency domain using `fft()`, what the output of this transformation is (complex numbers aka real and imaginary numbers), how to do `fft()` by hand (sort of) which dives into the dot-product, and understanding how phase of the signal moderates magnitude of the frequencies!




# Part 1: Creating a sine and cosine wave using parameters and `sin()` and `cos()` 

- We first start by setting parameters that will describe the wave. There are four parameters below that we will be specifying:
- `frq = 20`: This is the frequency measured in Hertz (Hz), this will determine how many oscillations there are in one second for the wave.
- `len = 1`: This is the duration in seconds of the signal, so how long the signal is.
- `smpfreq = 1000`: This is the sampling rate, which is how many data points (samples) we have for the signal in one second.
- `phs = 0`: This is the phase offset in radians, which tells us how much to shift the wave on the x-axis (time). Since starts at 0 and cosine starts at 1. 

After we specify our parameters, we modified the code a bit from the original guide to make it more digestable. The original guided coded the following: `ind = ((0:(len.*smpfrq-1))./(smpfrq).*(frq.*2.*pi))+(phs.*2.*pi);`. We broke that information down into three parts to explain what is going on:
- `samp = 0:(len.*smpfrq-1)`: Here we create a vector of samples that starts at 0 and ends one data point less than `smpfreq`. The ':' notation means that it creates a vector where the value before it is the starting values and the number after is the ending value and it increases in steps of 1. Thus for this example we get a vector from 0 to 999 at a step of 1, creating a vector with 1000 elements.
- `time = samp./(smpfrq)`: Taking each value within `samp` and dividing it by the sampling rate will now transform this vector of 1000 elements to one where starting at 0, each value after increase by 1/smpfrq and end at a value that is very close to 1 (1/999). Thus this becomes essentially a time vector where we start at 0 seconds and end on a value very close to 1 second but a little bit smaller.
- `angf = time .* (frq.*2.*pi)+(phs.*2.*pi)`: This part is new to me, but according to Grok we are transforming the time vector into an angular frequency vector, where now the values represent radian locations within 1 seconds. So it is basically a time vector with random information nested into it. These angular values are called radians, they are phase angles in radians. 
    - $`angf = 2\pi ft + 2\pi * phs`$
- Bonus: But another way to basically generate the time vector is by using this code which is essentially doing the same thing: `0:1/smpfrq:(1-(1/smpfrq))`.
- We should also quickly review what the operators for these lines of code represent, we can see below that we are using `.*` and `./`. These are known as **element-wise operations** that are done on arrays. So essentially, if we have `.*` we basically have two vectors of the same length and we are saying that we want all elements of the first vector to be multiplied by the **corresponding elements** of the second vector. The same logic applies when dividing vectors using `./`. Additionally, these operators also work with scalars!
- Anyway the calculation of the 'angf' object seems pretty confusing, but we have done this before in Mike x Cohen approach-it's just that we never saved that information as an object and then ran the `sin()` function on it- we did it within the sin() function but it's the same thing!
- The `sin()` and `cos()` functions take the phase angles in radians present in the `angf` vector (1,000 of them) and computes the sine and cosine of each one (respectively). Essentially we are taking our vector of radians (which for our example ranges from 0 to 125) and restricting these values to be between -1 and 1 (this is because we did not specify a parameter for the amplitude above, so the default is +/- 1). So this means that as the values in our angular vector increases, the transformation from `sin()` or `cos()` will result in a value between -1 and 1, and these values no longer have a linear relationship with the angular vector since the outcome is a set of values that essentially increase and then decrease over and over again.  

```
% Remove all objects in the working environment
clear all
close all

% get a sine and cosine wave of equal frequency and plot them
frq = 20; % Hz
len = 1; % seconds
smpfrq = 1000; % Hz
phs = 0;
ind = ((0:(len.*smpfrq-1))./(smpfrq).*(frq.*2.*pi))+(phs.*2.*pi);
sinwav = sin(ind);
coswav = cos(ind);
figure;
plot(sinwav);
hold on;
plot(coswav,'r');
```

- Below we have the generated sine and cosine wave. We see that the information from these waves matches that of the parameters we set. For example, there are twenty oscillations (peaks) in the data below, the amplitude ranges between -1 and 1 (because we did not specify this and that's the default), and we see that this is plotted over 1000 samples, which is our sampling rate. Actually, we modified the original code to have the time vector in the x-axis to confirm that we did generate a wave of 20 Hz, meaning that the 20 oscillations occurred within 1 second as demonstrated below. 

| Generated Sin and Cosine Wave | 
|-------------------------------|
| <img width="437" height="393" alt="Screenshot 2025-10-19 at 4 53 36 PM" src="https://github.com/user-attachments/assets/309760aa-1f4c-4225-a55b-ac0d18d4de87" />

# Part 2: Running `fft()` on the sine and cosine waves

- Below we use the `fft()` function that computes the Discrete Fourier Transform (DFT) using the Fast Fourier Transform (FFT) approach, basically it is a really efficient way of transforming the time-series information into the frequency domain. Essentially, the FFT **decomposes** the signal into **constituent frequencies**, and the amplitude indicates how strong each of the frequencies are in the signal (if they are not present then the resulting value is 0). The output from this is going to be a vector that is the same length as the sine/cosine vector. However, this vector is made up **complex numbers**, where there is a real number that is being added or subtracted by an imaginary number. We can extract the real numbers using `real()` and the imaginary using `imag()`, which is what we do to plot this information. 

- 

```
% get the FFT of the waves and plot the real and imaginary components
fftsin = fft(sinwav);
figure;
subplot(2,1,1);
plot(real(fftsin));
subplot(2,1,2);
plot(imag(fftsin),'r');

fftcos = fft(coswav);
figure;
subplot(2,1,1);
plot(real(fftcos));
subplot(2,1,2);
plot(imag(fftcos),'r');
```

- First let's start by discussing the output of running `fft()` on the sine wave (the output for consine is structurally the same). We see that we get a vector that is the same length as the sine wave (which is the same length as the number of data points aka samples in one second). As mentioned, each element within the vector is a complex number that has a real and imaginary part. We can use the `real()` and `imag()` function to extract one or the other.

- The middle plot represents the real and imaginary numbers from `fft()` on the sine wave. The real numbers, while showing some activity, is basically supposed to be flatline, and we can kinda notice that by looking at the scale of the graph (top part). The imaginary part is the most important part, where we see (it is difficult) that we have activity at 20 Hz and at 980 Hz, except at 20 Hz this activity is negative and at 980 Hz this activity is positive- this antisymmetric activity is to be expected since the sine function is odd. But basically here we have a very raw indication of seeing the amplitude of our time-series data at the correct frequency- it was able to showcase that information, but it needs some additional transformation to correctly rescue the amplitude. 

- Interestingly for cosine we kinda see a switch that occurs. For starters the values of interest to us are the real numbers, not the imaginary numbers. This is because cosine is even (whatever that means), so the FFT that is produced is 'purely real'. Sine and cosine waves only differ in their phase (sine phase = 0; cosine phase = 90), so this little experiment shows how the `fft()` output **is sensitive** to the phase of the wave.   


| `fft` Output | Plotting sine real and imaginary | Plotting cosine real and imaginary |
|--------------|----------------------------------|------------------------------------|
| <img width="303" height="501" alt="Screenshot 2025-10-19 at 5 19 34 PM" src="https://github.com/user-attachments/assets/7afc7033-47ca-4199-a5cd-c535cfd2011b" /> |  <img width="436" height="391" alt="Screenshot 2025-10-19 at 5 25 08 PM" src="https://github.com/user-attachments/assets/d0fb7cdb-aeff-44ef-9498-72d0b84cbdd6" /> | <img width="436" height="391" alt="Screenshot 2025-10-19 at 5 25 23 PM" src="https://github.com/user-attachments/assets/11dfbd85-6ff3-4441-951b-3039e83cd9b5" /> |


# Part 3: Running `fft()` by "hand", kinda

- So something crucial that we need to discuss to understand how `fft()` works is the dot product. Essentially, the dot product is another term for doing this operation `.*`, where the elements of one vector are multiplied by the corresponding elements of a second vector and then these products are summed (you need to use `sum()` on the output from `.*`). In other words, we are basically calculating an **uncentered covariance between two numeric variables**. 

- In the code below, we are calculating an interaction between a sine and cosine wave and one between a sine wave and itself. To be more specific, the sine cosine waves are the same ones we generated in the previous section, the one from a time-series signal of 20 Hz. Remember, sine and cosine waves are essentially the same, except that the cosine wave is phase shifted by 90 degrees. This is important to note because the 90 degrees shift is essentially like the 'farthest' a wave can be from another wave, which essentially makes them **orthogonal or independent**. Thus, when we do element-wise multiplication of two vectors that are orthogonal (sine x cosine), the sum of those products will be 0! On the contrary, multiplying a vector by itself and taking the sum of the products (the covariance of a vector by itself is the variance), is essentially the strongest or largest relationship value we can calculate. Thus we are essentially calculating `fft()` by hand, by basically calculating the covariance of the sine vector by itself and the covariance of the cosine vector by itself, which will produce the same magnitude that we observed in the plots of the previous section- while also showing that multiplying by orthogonal vectors produces a dot product of 0.

- The reason why this section is labeled as 'kinda', is because we are doing `fft()` but only for one frequency, that of 20 Hz! To really do `fft()` by hand, we would have created a for loop, where in each iteration we increase the frequency by 1, save that information, and repeat the process until we reach the max number of frequencies we can estimate a magnitude for (Nyquist frequency). For learning purposes, we will cover this in a later section, even though none of that code is present in the actual guide. 

```
% calculate the FFT results at the signal frequency "by hand" and plot the result as a vector
figure;
subplot(2,1,1);
sigsinwav = sinwav;
plot(sigsinwav .* coswav)
subplot(2,1,2);
plot(sigsinwav .* sinwav)
coscmpsin = sum(sigsinwav .* coswav)
sincmpsin = sum(sigsinwav .* sinwav)
figure;
plot([0,coscmpsin],[0,sincmpsin]);
set(gca,'xlim',[-600 600],'ylim',[-600 600])

figure;
subplot(2,1,1);
plot(coswav .* coswav)
subplot(2,1,2);
plot(coswav .* sinwav)
coscmpcos = sum(coswav .* coswav)
sincmpcos = sum(coswav .* sinwav)
figure;
plot([0,coscmpcos],[0,sincmpcos]);
set(gca,'xlim',[-600 600],'ylim',[-600 600])
```

- The plots we see below represent the **magnitude of the dot product** from the cosine wave (x-axis) and the sine wave (y-axis) on the waves we generated in the previous section (20 Hz sine and 20 Hz cosine). Thus, when we plot the dot product of let's say the sine wave with a cosine wave of the same frequency and a sine wave of the same frequency, we can see that for the x-axis this produces zero (smallest possible magnitude; orthogonal) and for the y-axis it produces 500 (largest possible value; variance).

- So essentially a main take away from this section in terms of largest possible and smallest possible dot product that can be produced, is that this calculation is **moderated by phase**. Notice that the waves we are comparing to each other all have the same frequency! Yet their relationship value, which is the dot product, differs, essentially become zero in some cases!! Essentially this is showing a **major limitation** of using real or imaginary numbers **separately** as indicators of covariance between sine and cosine waves!
 

| Dot Product of Sine wave with Cosine wave and itself | Dot Product of Cosine wave with itself and a Sine wave |
|------------------------------------------------------|--------------------------------------------------------|
| <img width="436" height="391" alt="Screenshot 2025-10-19 at 6 58 22 PM" src="https://github.com/user-attachments/assets/ce7ef47b-d114-4bc2-8e9f-68d2454e6328" /> | <img width="436" height="391" alt="Screenshot 2025-10-19 at 6 59 19 PM" src="https://github.com/user-attachments/assets/aafbd0fc-83c6-46af-b963-d5c2e7a28255" /> |


# Part 4: Running `fft()` by hand, kinda on a 45 degree shifted cosine wave

- This next part is important because it builds off the idea that we saw above. As mentioned, all of these waves we are comparing have the same frequency, yet the magnitude (calculated by the dot product) varies as a function of wave phase. Here we see essentially what the magnitude is of a cosine wave that has been shifted by 45 degrees instead of 90 when we calculate a dot product between it and the same waves from above (sine wave and 90 degree cosine wave). 

```
% generate a cosine wave that is shifted by 45 degrees
frq = 20; % Hz
len = 1; % seconds
smpfrq = 1000; % Hz
phs = 45 ./360; % the relative phase advance in fraction of radiants
angf = ((0:(len.*smpfrq-1))./(smpfrq).*(frq.*2.*pi))+(phs.*2.*pi);
wav = sin(angf);
figure;
plot(wav);


% calculate the FFT results at the signal frequency "by hand" and plot the result as a vector
figure;
subplot(2,1,1);
plot(wav .* coswav)
subplot(2,1,2);
plot(wav .* sinwav)
coscmpwav = sum(wav .* coswav)
sincmpwav = sum(wav .* sinwav)
figure;
plot([0,coscmpwav],[0,sincmpwav]);
set(gca,'xlim',[-600 600],'ylim',[-600 600])
```

- Not surprisingly, we see that for both cosine and sine magnitudes, that the value captures some hybrid rather than its full effect. Essentially, we are seeing an attenuated amplitude by either approach- thus again putting emphasis on the limitation from using this approach (relying on real and imaginary numbers separately) to reconstruct the amplitude of the frequencies in the signal. 

| 45 degree cosine dot product with original sine and cosine wave |
|-----------------------------------------------------------------|
| <img width="436" height="391" alt="Screenshot 2025-10-19 at 7 11 04 PM" src="https://github.com/user-attachments/assets/b3f33a56-0d9a-4918-ad2f-29e8b5f9dbf6" /> |


# Part 5: More accurately doing `fft()` by hand

- So I generated this part to better explain what was occurring in part 3. The last two sections were called doing `fft()` by hand, but the real focus was mostly on how signal **phase moderates the magnitude** in the frequency domain. In this section we will control for this by calculating several dot products between sine waves of the same phase- thus any differences that emerge from calculating the dot product (magnitude) will be strictly due to differences in frequencies across the sine waves. 

- There are aspects of the code below that should be covered. So here we are recreating the same sine wave as above, one with an amplitude of 1 (not specified so it will be this by default), a frequency of 20, and a phase of 0. We then have a section to set the parameters for the DFT- where we specify what the max magnitude that we can calculate, which is called the Nyquist frequency (it is always the sampling rate divided by 2) and an empty vector from 0 to the Nyquist frequency that will contain the dot product of the produced sine wave against the 20 Hz one. 

- The for loop modifies the calculation of the new sine wave by changing the frequency. It does this by indexing the vector `freqs`, that starts at 0 and ends at 500 Hz (Nyquist frequency). Does, each iteration of the for loop will produce the dot product of the original sine wave and a new sine wave of a different frequency. 

- This dot product (magnitude) is plotted below along with the output of running `fft()`. Additionally we normalized we also were able to correctly recover the original amplitude of the signal by normalizing the dot product (divide by the number of samples used to create it) and multiplying by 2 (basically, the amplitude is divided by half when `fft()` is run because half of it is saved on like a mirroring frequency, thus to recover this we multiply the magnitude we have by 2). 

```
% Define the signal (same as previous example)
len = 1; % seconds
smpfrq = 1000; % Hz
phs = 0;
samp = 0:(len*smpfrq-1); % Create a vector of samples (0 to 999)
time = samp/smpfrq; % Create the time vector (0 to 0.999 s)
angf = time * (20*2*pi); % 20 Hz angular frequency
sinwav = sin(angf); % 20 Hz sine wave

% Initialize DFT parameters
fmax = smpfrq/2; % Nyquist frequency (500 Hz)
freqs = 0:fmax; % Frequencies from 0 to 500 Hz
dotprod = zeros(1, fmax+1); % Vector for sine components (0 to 500 Hz)

% Compute DFT sine components "by hand"
for ii = 1:length(freqs)
    frq2 = freqs(ii); % Current frequency (0 to 500 Hz)
    angf2 = time * (frq2*2*pi); % Angular frequency for test wave (no phase needed since phs=0)
    sinwav2 = sin(angf2); % Test sine wave
    dotprod(ii) = sum(sinwav .* sinwav2); 
end

% Compute MATLAB's FFT for comparison
fft_result = fft(sinwav);
fft_imag = imag(fft_result(1:length(freqs)));

% Plot the results
figure;
plot(freqs, dotprod, 'b-', 'LineWidth', 2);
hold on;
plot(freqs, fft_imag, 'r--', 'LineWidth', 1);
xlabel('Frequency (Hz)');
ylabel('Imaginary Component');
title('DFT Sine Components vs. FFT Imaginary Part');
grid on;
xlim([0 35]);


% Recover the amplitude
dotprod_n = dotprod./N.*2, % Normalize then multiply by 2
fft_imag_n = fft_imag./N.*2 % Normalize then multiply by 2

figure;
plot(freqs,  dotprod_n,'b-', 'LineWidth', 2);
hold on;
plot(freqs, fft_imag_n, 'r--', 'LineWidth', 1);
xlabel('Frequency (Hz)');
ylabel('Imaginary Component');
title('DFT Sine Components vs. FFT Imaginary Part');
grid on;
xlim([0 35]);
ylim([-1.1 1.1]);
legend('DFT (by hand)', 'FFT Imaginary (MATLAB)');

```

- Below we see how here using a for loop we can more accurately calculate `fft()` by hand and we can see how the results from the for loop and that of using the function are the same. Additionally, we see that by normalizing the magnitude and multiplying by 2 let us recover the original amplitude of the signal. 

| Calculating `fft()` by hand more accurately | Recover the Amplitude by Normalizing and .* 2 |
|---------------------------------------------|-----------------------------------------------|
| <img width="436" height="391" alt="Screenshot 2025-10-19 at 7 53 06 PM" src="https://github.com/user-attachments/assets/994d6d03-ad09-417b-a176-59469eee04ce" /> | <img width="436" height="391" alt="Screenshot 2025-10-19 at 7 52 23 PM" src="https://github.com/user-attachments/assets/2e559e37-d6f9-4057-ad7c-6ee50f1eee19" /> |

# Part 6: The Power Spectrum

- We are deviating again from the original code because there are aspects mentioned here that are redundant and not necessarily needed to understand what is going on. Essentially, this directly builds from the information from part 5, the normalization of the signal to recover the amplitude, except this time we are squaring these values to produce **power values**. Essentially, power values are the original amplitude of the signal squared. This is typically the values that we analyze from resting-state EEG data.

- Actually, the code below completely deviates from the code in the guide but it seems reasonable that it is doing what we think it is doing. So let's start by covering what we should already know. We first start by setting the parameters of the signal and this time we include the parameter `amp`, which represents the amplitude of the signal. Notice that when we use this information in the generation of the sine wave, that is comes **after** the sine wave is created from the information of the angular phase. 

- Next we run `fft()` on the signal like we have done before- again this will produce a vector of the same length as the number of samples in the sine wave (aka number of time points). We then use the length of the sine wave (number of time points), divide it by two to get the Nyquist frequency, and then create a vector which will represent the increase in frequencies from 0 to Nyquist by one (this may not work in other instances- not sure yet). 

- After that, we take the absolute value using `abs()` function on the complex numbers. This is awesome because now we can incorporate information from **both real and imaginary numbers**, which means that the phase of the sin wave **no longer** has any influence on the magnitude of the frequencies. In other words, we will get the same magnitude no matter what phase the signal is in (we can test this by changing the `phs` value to a non zero number). Additionally, we divide by the number of samples to normalize the magnitude, this this takes the sum of the products of the original sine waves with sine waves of different frequencies and divides by the number of elements that were used in the calculate to generate a covariance value rather than a sum. 

- The next part is a little bit tricky- essentially, when we run `fft()` we are splitting the original amplitude of the signal into two parts, one part that is saved on the left side of the frequency spectrum and the second part that is saved on the right side. In our code we used `fftsin(1:fmax+1)`, to basically extract magnitude values starting at 0 Hz and ending at Nyquist `(fmax+1)`, this is the left side of the spectrum and we basically throw out all the information from the right side. To recover that information that we threw out, we can multiply the information on the left size by 2, which is what we did in the section above. However, this only applies to the values that are within the DC value and Nyquist. Thus the `ampsin(2:end-1) = 2 * single_ampsin(2:end-1);` is basically multiplying the magnitude of only those values while leaving the DC and Nyquist values alone. 

- After that, we have our amplitude values again, fully recovered, and to calculate the power values we just take the amplitude and square it. That is how we generate the power spectrum, which is not the same as the power spectrum density!

```
% calculate the power spectrum
clear all
close all

% Define the parameters of the signal 
len = 1; % seconds
smpfrq = 1000; % Hz
amp = 3; % amplitude
frq = 20; % frequency (Hz)
phs = 0; % phase (radians)

% Create the vectors of interest
samp = 0:(len*smpfrq-1); % Create a vector of samples (0 to 999)
time = samp/smpfrq; % Create the time vector (0 to 0.999 s)
angf = time *(frq*2*pi); % 20 Hz angular frequency
sinwav = amp * sin(angf); % 20 Hz sine wave

% Calculate `fft()` from the signal
fftsin = fft(sinwav);

% Set some parameters to make sense of the `fft()` output
N = length(sinwav); % Number of samples (1000)
fmax = N/2; % Nyquist frequency
freqs = (0:fmax) * smpfrq / N; % Frequencies from 0 to 500 Hz

% Calculate the amplitude of the signal
single_ampsin = abs(fftsin(1:fmax+1))/N; % Normalize signal by sample Num
ampsin = single_ampsin;
ampsin(2:end-1) = 2 * single_ampsin(2:end-1); % Doubles info except DC & Nyquist

% Calculate power 
powsin = ampsin.^2; % Power values

% Plot the amplitude of the signal signal
figure('Name', 'Amplitude and Power Spectrum of Sine Wave');
subplot(2,1,1);
plot(freqs, ampsin, 'b-', 'LineWidth', 2);
xlim([0 35]);
subplot(2,1,2);
plot(freqs, powsin, 'b-', 'LineWidth', 2);
xlim([0 35]);
grid on;
```

- Below we can see after plotting the amplitude and power values that they represent the same value as the parameter, which is a good thing!

| Amplitude and Power Spectrum |
|------------------------------|
| <img width="436" height="388" alt="Screenshot 2025-10-19 at 9 09 45 PM" src="https://github.com/user-attachments/assets/2d60b10c-6047-4f82-8617-287df6f14da9" /> |


# Part 7: The Power Spectrum of a More Complicated Sine Wave

- For this section we take it up a notch and generate a sine wave that is more complicated that what we have worked with so far. In the previous sections, we have worked with a simple sine wave that had one frequency, one amplitude and no phase value. Now, we have generated 4 sine waves that differ in these parameters and then summed them together to create a complex sine wave (not sure if this is the correct way). Then using what we have learned, we run `fft()` on the signal and recover the amplitude of the frequencies in the signal and then calculate the power values. 

- The code for this section is now more refined than before, and we can cover the areas of improvement. First lets start by the generation of the 'complex sine wave'. We see that this time instead of using scalers we created vectors for the amplitude, frequency, and for the phase. We left the parameters `len` and `smpfrq` alone however messing with these values should not interfere with the output! Anyway, we use a for loop to generate the different sine waves and then add them together to produce the 'complex sine wave'.

- Next, we use `fft()` on the sine wave to get the complex numbers that have information about the magnitude of different frequencies in the signal. We start by creating the variable `N`, which represents the number of samples in the signal. When we run `fft()` we divide the complex numbers by `N` to normalize the the output. After that, we extract the positive frequencies (the information on the left side), and we do that with the code `ftsin(1:floor(N/2)+1`. Essentially what this is saying is keep the normalized magnitude information from the first value (DC) up to the nyquist (which is essentially the sample number divided by 2, but we add one to include us starting at DC). Then from these values we take their absolute power with `abs()`, thus providing a magnitude that is robust to phase shifting in the signal and then we multiply these values by two to make up for the loss of information from the negative frequencies and we only do this for the values between DC and the Nyquist. After that, we take the square of these values to produce power values. And we are done!

```
% Calculate the power spectrum
clear all
close all

% Define the parameters of the signal 
len = 1; % seconds
smpfrq = 1000; % Hz
amp = [3, 5, 8, 14]; % amplitude
frq = [20, 15, 10, 30]; % frequency (Hz)
phs = [0, 0, pi, pi/2]; % phase (radians)

% Generate vectors of interest
samp = 0:(len*smpfrq-1); % Sample indices (0 to 999)
time = samp/smpfrq; % Time vector (0 to 0.999 s)

% Generate the sine waves
sine_wav = zeros(length(amp), length(time));
for ii = 1:length(amp)
    sine_wav(ii,:) = amp(ii) * sin(2*pi*frq(ii)*time + phs(ii));
end

% Combine all the waves into one
complx_sine = sum(sine_wav, 1); % Sum along rows

% Plot each wave individually
figure;
subplot(5,1,1);
plot(time, sine_wav(1,:));
title('Wave 1');
subplot(5,1,2);
plot(time, sine_wav(2,:));
title('Wave 2');
subplot(5,1,3);
plot(time, sine_wav(3,:));
title('Wave 3');
subplot(5,1,4);
plot(time, sine_wav(4,:));
title('Wave 4');
subplot(5,1,5);
plot(time, complx_sine, 'r');
title('Wave 1 + Wave 2 + Wave 3 + Wave 4');

% FFT computation
N = length(complx_sine); % Number of samples (1000)
fftsin = fft(complx_sine)/N; % Compute FFT and normalize by N
fftsin = fftsin(1:floor(N/2)+1); % Take positive frequencies (up to Nyquist)
ampsin = abs(fftsin); % Magnitude of FFT
ampsin(2:end-1) = 2*ampsin(2:end-1); % Double amplitudes for non-DC, non-Nyquist components

% Frequency vector
fmax = smpfrq/2; % Nyquist frequency (500 Hz)
freqs = (0:floor(N/2))*(smpfrq/N); % Frequency bins (0 to 500 Hz)

% Power spectrum
powsin = ampsin .^ 2; % Power = amplitude squared

% Plot the amplitude and power spectrum
figure('Name', 'Amplitude and Power Spectrum of Sine Wave');
subplot(2,1,1);
plot(freqs, ampsin, 'b-', 'LineWidth', 2);
xlim([0 35]);
xlabel('Frequency (Hz)');
ylabel('Amplitude');
title('Amplitude Spectrum');
grid on;

subplot(2,1,2);
plot(freqs, powsin, 'b-', 'LineWidth', 2);
xlim([0 35]);
xlabel('Frequency (Hz)');
ylabel('Power');
title('Power Spectrum');
grid on;
```

- The plot to the left shows the four sine waves that we created using the for loop. We see that these waves vary by their amplitude, frequency and phase. The red wave at the bottom is a sum of all these waves- we can see that the peaks now look more irregular- that's because this new sine wave is a combination of the different frequencies and their amplitudes. 

- The plot to the right is the `fft()` normalized output- we can see that we have correctly recaptured the amplitudes of the sine waves that make our 'complex sine wave' and have also plotted the power values. 


| Simple Sine Waves and the Sum of Them | Amplitude and Power of the Summed Sine Wave |
|---------------------------------------|---------------------------------------------|
| <img width="438" height="383" alt="Screenshot 2025-10-19 at 9 42 37 PM" src="https://github.com/user-attachments/assets/a6704c3a-bf1e-4b7d-a3ad-28f9bfac9a73" /> | <img width="438" height="383" alt="Screenshot 2025-10-19 at 9 43 47 PM" src="https://github.com/user-attachments/assets/6bf40cac-8526-4ba1-8d7e-b301be46c5cd" /> |



