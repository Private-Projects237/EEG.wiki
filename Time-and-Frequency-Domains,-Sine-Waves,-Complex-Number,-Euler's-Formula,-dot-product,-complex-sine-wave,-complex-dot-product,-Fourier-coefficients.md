# Overview

Here we will be briefly covering what information from a signal becomes present to us when it gets translated into the frequency domain. Additionally we will be covering some information over sine waves.

| Time vs Frequency Domain  |
|---------------------------|
| <img width="605" alt="Screenshot 2025-02-11 at 12 12 08 PM" src="https://github.com/user-attachments/assets/6e2bf95b-9fa3-4466-b1ff-8fe7bef6a85f" /> |

In the top row we can see three different signals. The first two are pure sine waves and the third one is a complex sine wave made up of the first two. Starting with the first plot, we see that the oscillating signal is centered at 0, it has three peaks in a time-span of one second (indicating its a 3 Hz signal), and the distance between the peak (highest point) and the trough (lowest point). This distance between the peak and trough divided by 2 gives us the amplitude. We can now see this exact same information more clearly in the frequency domain. This same logic applies to the other two signals in the time domain. 

| Time (Noise) vs Frequency Domain |
|----------------------------------|
| <img width="605" alt="Screenshot 2025-02-11 at 12 17 08 PM" src="https://github.com/user-attachments/assets/0eb835e3-e2d3-45bc-ba72-055705d71fc3" /> |

Here we see the full strength of implementing frequency domain plots. In the time domain, we have signals that had a lot of noise introduced into them. Notice that now it is very difficulty to determine the amplitudes of the wave and what frequency makes them up. This is especially true for the third signal. However, when we translate the signal into the frequency domain, we now can see the frequencies that make up the signal and can distinguish the true signal from the noise. Notice that the noise is made up of a bunch of different frequencies (**broad band noise**) at very low amplitudes. So the conclusion is the noise is much more deleterious in the time domain rather than the frequency domain. 


### Concepts Needed to do FFT

The following information is from chatGPT:

- **sine wave**: A simple periodic wave form defined as $`y(t) = Asin(2\pi ft + \phi)`$. Where $`A`$ is the amplitude, $`f`$ is frequency and $`\phi`$ is the phase. This is important to note since EEG signals can be broken down into **sine wave components**
- **complex number**: This is a number where there is a real number ($`a`$) that an imaginary number $`bi`$ is being added to. It can be written as $`z = a + bi`$. This is important because complex numbers are used in Fourier Transform to represent both **amplitude** and **phase** of sine waves- it carries that information.
- **dot product**: It involves multiplying two vectors in a specific way to produce a scalar value that represents the **similarity** between those vectors. It can be noted as $`A*B = |A||B| \cos(\theta)`$, where $`\theta`$ is the angle between the two vectors. This is important because in EEG we compare since waves using the dot product apart of the Fourier analysis.
- **complex sine waves**: A complex sine wave is the **Euler's formula**. This means that both a sine wave and a cosine wave are combined into a single complex quantity, which allows us to represent the phase and amplitudes of a wave- it is crucial for Fourier Transform. It is noted as: $`e^{i2\pi ft} = \cos(2\pi ft) + isin(2\pi ft)`$
- **complex dot product**: This extends the regular dot product by including **phase information**. This helps extract both power and phase of oscillations in different frequency bands.
- **Fourier Coefficient**: This represents how much of a specific frequency is present in a signal. It is computed using **Fourier Transform**, which projects the signal onto sine waves of different frequencies. This is needed to do **time-frequency analysis**, **spectograms**, and **brain state classifications**.  

| Need to know to master FFT  |
|-----------------------------|
| <img width="894" alt="Screenshot 2025-02-11 at 12 25 09 PM" src="https://github.com/user-attachments/assets/34f3f71a-1cd2-4a53-8343-080bb891d885" /> |



