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

Again the lowest we can go in terms of frequency is 0 and that is called the **direct current (DC)**. Mathematically if we were to put this in the Fourier transform equation up above, this would produce a vector of 1's. Thus when you do the dot product between this and the signal, the result you get back is the **average of the signal** after normalization.  

| Lower Bound Frequencies |
|-------------------------|
| <img width="791" alt="Screenshot 2025-02-15 at 10 13 47 AM" src="https://github.com/user-attachments/assets/9b2261c5-c5f1-4ede-b511-4581bfa639d5" /> |

The highest frequency we can measure (potentially) is dependent on the number of points (sampling rate) we can place on it. We need at minimum two points (samples; **Nyquist frequency**) in a single oscillation of a signal to essentially reconstruct it. Anything less than this and the reconstruction of the signal will fail- known as **aliasing**. Also in practice we could technically still miss a cycle with only two samples per cycle.  

| Two samples per cycle | Less than two samples per cycle (Aliasing) | Two samples per cycle but still fails |
|-----------------------|--------------------------------------------|---------------------------------------|
| <img width="931" alt="Screenshot 2025-02-15 at 10 22 33 AM" src="https://github.com/user-attachments/assets/3ec3ccc4-5bf6-4161-a0fb-5f9b3d602329" /> | <img width="696 " alt="Screenshot 2025-02-15 at 10 20 55 AM" src="https://github.com/user-attachments/assets/d213763d-1932-4d4d-a370-0392cf1f15b1" /> | <img width="696" alt="Screenshot 2025-02-15 at 10 21 50 AM" src="https://github.com/user-attachments/assets/92360b56-7c1f-41dd-875c-66922dd2b019" /> |

### Positive and Negative Frequencies

If we look at a power spectrum of the FFT, it would look something like this. We have some frequency structure we would expect but once we get above the **Nyquist frequency** we are going to get something that is a mirror image of the left side. This what to expect when you take the FFT of a **real value** (it gets more complicated when you do FFT on a complex number). We call the frequencies that go from 0 to Nyquist are called **positive frequencies**. Interestingly, the waves past Nyquist are getting slower and slower but not because they actually are- this is due to aliasing. So what we do is after we past Nyquist we start to count the Hz going down instead of going up. The only difference between left and the right is that there is **DC (0 Hz) on the left** and that does not exist on the right. 

In practice people do not show the full spectrum- they don't even fully show the full positive spectrum. They just pick a value below Nyquist as a cut off that makes sense for them. ALSO, in a few disciplines they will display the plot below flipped. 

| Positive and Negative Frequencies |
|-----------------------------------|
| <img width="641" alt="Screenshot 2025-02-15 at 10 32 38 AM" src="https://github.com/user-attachments/assets/4f09c079-e2e8-4f1e-9a17-ace5fe0f0001" /> |

Why does this positive and negative part exist? Well, it turns out the amplitude of your signal gets split with half going to the positive side and the other half going into the negative side. This is a consequence of defining a real value cosine wave from complex exponentials. Remember in the FFT we are using complex sine waves (Euler's formula) to represent all of the information in a real value signal. So how do we get a real value signal from complex value numbers? We do that with this formula where we go down line by line. In the second line, the negative exponential corresponds to the positive frequencies and the positive exponential corresponds to the negative frequencies. 


| Math Explaining Why we have Split Amplitudes |
|----------------------------------------------|
| <img width="663" alt="Screenshot 2025-02-15 at 10 43 01 AM" src="https://github.com/user-attachments/assets/8b90f465-2787-4ac0-93cf-1d3a945dab3f" /> |

The reason our frequency vector is made up of exactly `N/2+1` is because we want to stop at the Nyquist frequency, which is the sampling rate/2 (N/2) but we need to account for the additional 0 Hz. Thus, this gives us `N/2+1`. Sometimes people in code write the following which is also correct but I don't like it: `hz = linespace( 0, srate, N)`; This line of code gets all the frequencies in the FFT but only the ones at or below Nyquist are actually interpretable. 

| Explanation for `N/2+1` |
|-------------------------|
| <img width="674" alt="Screenshot 2025-02-15 at 10 43 44 AM" src="https://github.com/user-attachments/assets/3b873603-c2a1-41e3-ab2b-4774fda18abf" /> |

### Accurate Scaling of Fourier Coefficients

Below we have some code where we are creating a sine wave. If we remember the code to create a sine wave, we know that a value multiplied to it is the **amplitude**. In the code below, there is no value there thus the amplitude should be equal to one. When a bar plot is created, we see that the amplitude is **not 1** instead it is around 150- what is going on?  

| Not Normalized Amplitude |
|--------------------------|
| <img width="651" alt="Screenshot 2025-02-15 at 11 20 43 AM" src="https://github.com/user-attachments/assets/42e8601e-62cd-4d2f-9081-8e7ad461edb2" /> |

There are two reasons for this:

1.`fft` is using the dot product, which is the sum of all the element wise multiplications. We need an average value of this so we divide by the number of data points in the signal.

2.`fft` splits the amplitudes of the signal and puts half in the "positive frequencies" and the other half in the "negative frequencies "- thus we need to multiply the "positive frequencies" by two. 

To recover the accurate units from the signal you need to use both **normalization techniques**. Quick disclaimer, you are not supposed to double the values from the frequency of 0. There is a second point to be addressed- both **scaling factors** change the y-axis but they **do not change** the shape/distribution of the spectrum. This means that if no normalization factors are used, the distribution will be the same, therefore scaling technically can be considered **optional**. So depressing!!

| Normalization is Optional :( |
|------------------------------|
| <img width="724" alt="Screenshot 2025-02-15 at 11 36 40 AM" src="https://github.com/user-attachments/assets/6be025e1-ac85-49e3-b81c-cbede73c98fd" /> |

### The perfection of the Fourier transform

The transformation from the time domain into the frequency domain is **perfect**. No information gets lost when this is done- or when we go back and forth. This goes on for 10 minutes but I don't think the specifics here are important. 

### The inverse Fourier transform

We will discuss the **inverse Fourier transform** which is getting back to the time domain (original signal) from the frequency domain. In the inverse Fourier transform, we start off with the complex values **Fourier Coefficients**. What we want to do is reconstruct the signal in the time domain. We start off with one Fourier coefficient (FC) in the complex plane, which is represented by phase, coordinate, distance from the origin. Now this  FC will represent frequency value 1. Now we take the FC and multiply it by a **template complex sine wave (TCSW)**- it is called that because its amplitude is set to 1 and phase is set to 0. Then we do this again with another FC that represents another frequency and multiply it to a TCSW, which corresponds to the frequency of that FC. This continues until we reach N FC. After we do this, we sum the products of the FC and TCSW, which recreates the signal!
 
| Visualizing for inverse FFT works |
|-----------------------------------|
| <img width="871" alt="Screenshot 2025-02-18 at 1 05 23 PM" src="https://github.com/user-attachments/assets/07ac603e-b7ef-42bb-9200-cd15c7a7d267" /> |


Here is pseudo code to do this. We loop over the number of frequencies and then follow with what was mentioned above. There is no dot product here, we are multiplying TCSW by a constant, the FC is a constant, and then add them all up. 

| Pseudo Code |
|-------------|
| <img width="871" alt="Screenshot 2025-02-18 at 1 07 22 PM" src="https://github.com/user-attachments/assets/0d1b99f6-bbb5-4a49-98dc-c7070acde0a9" /> |

So this tells us that we can get from the time domain to the frequency domain using the **forward Fourier transform**. Additionally, we can get from the frequency domain back to the time domain with the **inverse Fourier transform**. Both of these directions are perfect! No information gets lost doing this back and forth. So what is the point of the inverse Fourier transform? Well there are two reasons.

1. To filter the data (spectral source separation)

2. Decrease computation time (convolution theorem)

| Two reasons to use the inverse Fourier transform |
|--------------------------------------------------|
| <img width="706" alt="Screenshot 2025-02-18 at 1 10 38 PM" src="https://github.com/user-attachments/assets/46102fd1-54c1-496a-9eaf-42267217d191" /> |

### Frequency resolution and zero padding

We have covered that the **frequency resolution** (the number of frequency points you get) corresponds with the number of **time points** in the signal- we saw that with the loop that does the dot product. We will now discuss **modifying** the resolution when we need to and that is called **zero-padding**.

Here is a brief reminder that the number of sine waves with different frequencies we can construct is a product of (`N`), where `N` is the length of the signal (number of time points in the signal). We also have the reconstructed frequencies in Hz at the bottom. 

| Frequency Resolution Depends on Number of Time Points |
|-------------------------------------------------------| 
| <img width="704" alt="Screenshot 2025-02-19 at 1 07 57 PM" src="https://github.com/user-attachments/assets/0b701ab3-a2dd-4a1a-85b3-c10882e38282" /> |

The implication of this is that if you have a signal with few time points, the frequency bounds are fixed from the low end (0) and the upper limit (Nyquist frequency). We will assume for now that the signal has a **fixed sampling rate**, so all we can do is take shorter or longer segments of that signal (plot on the left). Now, what we can do is just introduce more time points into the signal (if possible), which will give us better frequency resolution (middle). We can take this to an even more extreme by making the signal even longer, which will produce very high frequency resolution (right). 

| Few Time Points Across Many Frequencies | Adding More Time Points | Adding Many More Time Points |
|-----------------------------------------|-------------------------|----|
| <img width="591" alt="Screenshot 2025-02-19 at 1 09 58 PM" src="https://github.com/user-attachments/assets/220cfb24-d42d-4340-95f3-3b5ed2a71097" /> | <img width="591" alt="Screenshot 2025-02-19 at 1 11 45 PM" src="https://github.com/user-attachments/assets/d02c53b0-c014-42bf-bd87-b539c08ef8b4" /> | <img width="591" alt="Screenshot 2025-02-19 at 1 13 44 PM" src="https://github.com/user-attachments/assets/03d6642e-8967-4694-a64d-7e45798c05bf" /> |

Now the explanation above was looking at the influence of time points on frequency resolution while keeping the sampling rate constant. However, we can mess with the sampling rate to get better frequency resolution. On the left we have our previous example of a few time points. However, if we decrease the sampling rate (**down sample**) and keep the number of time points the same, that will increase the frequency resolution (right). HOWEVER, typically you down want to decrease the sampling rate to do this- mainly cause it can mess with upcoming analyses. 

| Few Time Points Across Many Frequencies |  Few Time Points Across Fewer Frequencies 
|-----------------------------------------|----------|
| <img width="591" alt="Screenshot 2025-02-19 at 1 27 20 PM" src="https://github.com/user-attachments/assets/0266c58c-fb83-4301-b334-b221152f1a90" /> | <img width="591" alt="Screenshot 2025-02-19 at 1 28 50 PM" src="https://github.com/user-attachments/assets/b547439f-4b36-4b14-8b26-dc2966af9a63" /> |

So what can we do if we want to have more frequencies between 0 and Nyquist? Specifically you want better frequency resolution but not for all the frequencies, just for some of interest (like those in the middle). What we can do is a procedure called **zero-padding**- this introduces a bunch of zeros at the end of the signal- so down below, the original signal had 20 time points and the one below has 40 times points- thus the one in the bottom will have two times better frequency resolution, which will be useful when we use the Fourier transform on it. 

| Zero Padding |
|--------------|
| <img width="591" alt="Screenshot 2025-02-19 at 1 35 56 PM" src="https://github.com/user-attachments/assets/d06d6e24-ab0c-4363-b790-cde0fe25ef6f" /> | 


