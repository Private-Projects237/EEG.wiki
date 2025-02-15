# Overview

This page will cover any videos that discuss the Fourier transform in section 5.

### Frequencies in the Fourier transform

In the for loop below, we have as many iterations as there are number of time points in the signal. This value informs us how many frequencies we can extract information from starting with frequency number 0. Within the for loop, we see an exponential followed by the parameters we would expect to create a complex sine wave. However, we see that in this case we are using `-1i` instead of the positive version we learned during the Euler's formula section. Additionally, the time vector in this code is called `fourierTime` because it has been **normalized** to start at 0 and end in 1 (it will always do this)! So this is **not** the same as the time vector we used to create the signal. The `(fi-1)` portion are the different frequencies. However, it is important to note that the units in this sine wave are **not in Hz** instead they are **indices**. I am not fully sure what this means but the upside is that this code will work with data of any sampling rate or in different time units. The second line of code is creating the Fourier coefficients which is done by using the dot product between the signal and `fourierSin`, which is element wise multiplication followed by the addition of all the products. 

| Fourier Transform for loop |
|----------------------------|
| <img width="654" alt="Screenshot 2025-02-14 at 9 34 32 PM" src="https://github.com/user-attachments/assets/74b249b0-db3a-4b4e-9fbc-0e5ba732619d" /> |


The formula that we used to convert the indices from above into units of Hz is the following. We say that the vector of Hz starts at 0 and ends at the **Nyquist frequency** (`srate/2`) and gets there in the number of time points equal to the signal length divided by 2 and then plus one (`N/2+1`). So if there is a sampling rate of 500 and we have 1200 time points for the original signal, then the Hz vector will start at 0 and end in the sampling rate divided by 2 (250) and do so in the number of time points in a signal (1200) divided by 2 (600) and then plus one (601). We do this to get the frequencies of **all values between 0 and the Nyquist frequency**. One more important thing, the 0 is the **lower bound** and the Nyquist frequency is the **upper bound** of what we can reconstruct from the Fourier transform. 

| Convert Indices to Hertz (Hz) Formula |
|---------------------------------------|
| <img width="696" alt="Screenshot 2025-02-14 at 9 40 19 PM" src="https://github.com/user-attachments/assets/123f4025-00c2-4ad5-93c1-705dae9f136d" /> |



