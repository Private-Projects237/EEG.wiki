# Running FFT on a sinusoid wave to obtain power

To be continued with: 
- [Understanding Power Spectral Density and the Power Spectrum](https://www.youtube.com/watch?v=pfjiwxhqd1M)


Let's first start by creating a new sinusoid wave using the same rule as above. We will again create this in MATLAB. First we will assign `fs` which traditionally is the sampling frequency. `t` is the time vector and in this notation the '0' represents the starting point of zero, the '1/fs' represents the unit of increment increase (or decrease) and the '5-1/fs' represents the stoping value. The ':' in between these values gives each one the respective role. The `freq` object is also vector that is the same length as `t`. This variable also starts at '0' but goes up in increments of 'fs/length' and ends in the value 'fs-1/fs'.

Now then what do these values mean? For `t`, it is a vector that starts at 0 and increases by 0.002 until it reaches 4.998 (which takes 2,500 values). `freq` also starts at 0 and increases by 0.2 until it reaches the value 499.998. Therefore, both of these vectors are similar to each other except `freq` has the same values x 100 (kinda). 


## 1. Create a time signal

```
fs = 500
t = 0:1/fs:5-1/fs;
freq = 0:fs/length(t):fs-1/fs;
A = [1 4];       % Amplitude
f = [100; 110];  % Frequency

xn = A*sin(2*pi*f*t);
N = length(xn);
```
![CreatedSignal](https://github.com/user-attachments/assets/5073d73a-add8-4c44-8f0c-82ff9035b974)

## 2. Run FFT to calculate Amplitude

|  _   |
|:----:|
![ChatGPT_Amplitude](https://github.com/user-attachments/assets/8dbe255b-d6a1-4e51-a322-1c111267877c)

```
xk = abs(fft(xn))/N; % Two-sided amplitude
xk = xk(1:N/2+1); % One-sided
xk(2:end-1) = 2*xk(2:end-1) % Double values except for DC and Nyuist

figure
plot(freq(1:N/2+1), xk, 'LineWidth',3)
grid on
title("Amplitude Using FFT")
xlabel("Frequency (Hz)")
ylabel("Amplitude")

```
![FFTAmplitude](https://github.com/user-attachments/assets/d7e28312-f259-4822-8939-66e20046f3c6)

## 3. Run FFT to calculate Power

|  _   |
|:----:|
![ChatGPT_Power](https://github.com/user-attachments/assets/2812c82e-b656-4294-aaa8-6019b91e72dc)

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

![FFTPower](https://github.com/user-attachments/assets/4bab333a-cd70-4ba1-8831-31128b634e89)


### 4. Run FFT to calculate Power (dB)

|  _   |
|:----:|
![ChatGPT_Power(dB)](https://github.com/user-attachments/assets/0b21dfa5-33c9-4251-92ba-10dd40679573)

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

![FFTPowerDecibel](https://github.com/user-attachments/assets/5489d688-4287-49dc-a43a-9c0a7b719d2f)

## Which one of these scaled should be used for rs-EEG research?

|  _   |
|:----:|
![UsePowerSpectrum(dB)](https://github.com/user-attachments/assets/a4c1b68d-47b7-4ff5-81bb-7bd3fd43a1d0)
