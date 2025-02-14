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


### Sine Waves


| Amplitude | Frequency | Phase | 
|-----------|-----------|-------|
| <img width="869" alt="Screenshot 2025-02-11 at 1 00 28 PM" src="https://github.com/user-attachments/assets/42db364d-31b0-476e-b4ae-4c37a68901e6" /> |<img width="869" alt="Screenshot 2025-02-11 at 1 01 40 PM" src="https://github.com/user-attachments/assets/e3e4df6a-7d48-4f01-b4b5-fc4e73b36c76" /> |<img width="892" alt="Screenshot 2025-02-11 at 1 06 27 PM" src="https://github.com/user-attachments/assets/b15a0d69-9615-403a-85ac-6be8d0e48096" /> |


- **Amplitude**: It stretches the y-axis of the sine function. The effect of A is to pull the positive parts up and the negative parts down. It has no effect on anything else aka the frequency and phase is the same between the two sine waves. 
- **Frequency**: $`f`$ is multiplying t or the time vector, which is important. The frequency indicates how many oscillations in a second will occur for that sine wave. Sometimes people describe this as fast or slow.
- **Phase**: indicates the shifting of the sine wave- it is additive. The phase of the sine wave is measured in **radians**. This parameter essentially states where the sine wave is when it crosses the value 0 (you can think of it like a y-intercept). In the example above we see basically two identical sine waves, however, when a sine wave has a phase of 0 it is called **sine** and if it has a phase of $`\pi/2`$ then it would be called **cosine**. These two waves are interesting because they are **orthogonal**, which means that their correlation is zero!

| Polar plot and the sine wave |
|------------------------------|
| <img width="404" alt="Screenshot 2025-02-11 at 1 08 30 PM" src="https://github.com/user-attachments/assets/9f35e8b8-4ca5-48df-b218-fe966068d693" /> |

The polar plot is really interesting (plot on the top left). It manipulates the amplitude of the sine wave (how far the red line is from the center) and the phase of the sine wave (moving the dot to different quadrants). Finally we can change the frequency with the sliding bar on the top right. 

### Complex Numbers

Here we can visualize real (blue) and imaginary (orange) numbers. Imaginary numbers really come from needing to solve equations in which the answer could not be obtain from real numbers (ex: $`x^{2}+1=0`$). Thus people created $`i = \sqrt{-1}`$. This idea then create the imaginary number plane. Now, combining both real and imaginary numbers (taking their sum) creates **complex numbers**. This is very useful for applications in signal processing, engineering, applied math, etc. 

Complex numbers contain a lot of information, much more than information just from real numbers. For example, with real numbers we can obtain information about the magnitude (how far it is from zero) and its sign (+/-). Complex numbers contain more information because they contain two parts (real number, imaginary number), and they both function as coordinates on a plane. With this coordinate, we can also extract the **magnitude** or the distance the dot is from the **origin**. Additionally, we can also get information about the angle of this line- also known as the **phase**. So essentially we see there is a lot of information that can be packed into the complex number, which will be important for the Fourier transform.


| Information Stored in Complex Numbers|
|--------------------------------------|
| <img width="767" alt="Screenshot 2025-02-11 at 5 38 09 PM" src="https://github.com/user-attachments/assets/a5922d5b-9bda-4071-887e-047025df0ba4" /> |


Now let's discuss **multiplying complex numbers**. When we do this, we are essentially distributing, essentially the same as we did in high school algebra. This means that both elements of the first complex number get multiplied to the two elements in the second complex number- these products are then summed together. Now, when we multiple $`i`$ by $`i`$, this gives us $`i^{2}`$, which simplifies to $`-1`$. Therefore the simplification of the multiplication can be seen below.

|Multiplication with Complex Numbers|
|-----------------------------------|
|  <img width="619" alt="Screenshot 2025-02-11 at 5 46 38 PM" src="https://github.com/user-attachments/assets/6642c871-9bbc-44ba-94ff-8465543250d2" /> |


Next thing to discuss is the **complex conjugate**. This is pretty simple, all we do is change the sign of the imaginary part- nothing else changes. Essentially we are multiplying the imaginary portion by -1. We can also plot this on a plane, we see that the conjugate of the complex number is just the initial coordinate flipped over the x-axis. 

| Conjugate of the Complex Number| 
|--------------------------------| 
| <img width="701" alt="Screenshot 2025-02-11 at 5 48 47 PM" src="https://github.com/user-attachments/assets/877a2120-6f13-409b-bbd2-39336d6a856d" /> |


What is the application of the conjugate? Below we have a complex number $`z = (3 \, 4i)`$. The question is what is the length of the line below, what is the magnitude aka what is the length to where this coordinate is from the origin? Now we know the answer is 5 because of the pythagorean theorem. Now let's say we multiply the complex number by itself, if we do the math we get $`-7+24i`$. This does not make any sense! However, if we **multiply** the **complex number** by its **conjugate**, then now we get the value 25, which is the distance of the line squared- this is called **power**. 


| Multiplying by Complex Number by Conjugate |
|--------------------------------------------|
| <img width="922" alt="Screenshot 2025-02-11 at 7 07 18 PM" src="https://github.com/user-attachments/assets/2496b00e-3929-4162-acbf-be74c66aae8c" /> |


### Euler's formula

We start by reviewing what $`e`$ is. It is used as a function where we have $`e^{x}`$. This function essentially gets really big as it passes the value 0 but when going the other direction it gets really really small but never reaches 0.

| Plotting e^x |
|--------------|
| <img width="724" alt="Screenshot 2025-02-11 at 7 25 03 PM" src="https://github.com/user-attachments/assets/cfc0c64a-19be-49c6-8079-8a06055e8ce4" /> |

Below is a polar plot where we have a cosine axis and a sine axis. This plot is often used interchangeably on the complex plane. So consine corresponds to the **real axis** and sine corresponds to the **imaginary axis**. Euler's formula is in the plot below but it is basically: $`e^{ik} = \cos(k) +i\sin(k)`$. This means that if we pick a point on the unit circle (the length of the circle from the origin is exactly one) we can characterize this by Euler's formuale. For example, if we pick a point somewhere on the circumference of the circle, that point will be represented as $`e^{ik}`$ with the angle being $`k`$ and $`i`$ is the imaginary operator. This dot is called a **unit vector**, which means it has a length of one. 

| Visualizing Euler's formula |
|-----------------------------|
| <img width="690" alt="Screenshot 2025-02-11 at 7 31 51 PM" src="https://github.com/user-attachments/assets/2792ad7a-140e-4727-bf49-d3d07873a6af" /> |

Now with the equation from above, we are limited because we can only calculate numbers that are in the circumference. However, we can modify the formulate by $`m`$ (magnitude), and that corresponds to the distance away from the origin. This leaves us with the formula: $`me^{ik} = m(\cos(k)+i\sin(k))`$

| Modified Euler's Formula |
|--------------------------|
| <img width="811" alt="Screenshot 2025-02-11 at 7 53 16 PM" src="https://github.com/user-attachments/assets/9538f7e8-4450-47be-8aa2-9538abff4655" /> |

We care about this because $`me^{ik}`$ can be used to represent a **Fourier coefficient**. This is because the $`m`$ holds amplitude information while $`k`$ is the phase information.

### The Dot Product

The dot product is a scalar (single number) and it reflects a mapping or relationship between two vectors that are the same size. Below are different notations of the same thing- these are all the dot product. 

| Multiple ways to notate the dot product |
|-----------------------------------------| 
| <img width="811" alt="Screenshot 2025-02-11 at 8 02 10 PM" src="https://github.com/user-attachments/assets/0e109b2b-2d75-4930-9d26-96f374e2d1d0" /> |


Below is an example of the dot product. Notice that they vectors **must** be the same length for this to work. Values in the same row get multiplied together and then these products get added to create one value. 

| Dot Product Example  |
|----------------------|
| <img width="848" alt="Screenshot 2025-02-11 at 8 08 10 PM" src="https://github.com/user-attachments/assets/c7c8718f-de97-4ce4-8aab-29efcc0be51b" /> |

Now there is also a **geometric perspective** of the **dot product** where there are vectors (list of numbers) are present in higher dimensional space. So if we have vectors with two elements, we can think of plotting them 2 dimensional space, because one column of that vector will represent a location on the x-axis while the second column represents a location on the y-axis. So then if we were to calculate the dot product between two vectors, then that will equal to the magnitude of $`a`$ times the magnitude of $`b`$ times the cosine of the angle between them ($`\theta_{ab}`$). We can see this formula in the figure below. So that means that the sign (+/-) of the dot product is **determined** entirely by the cosine of the angle between them. 

| Dot Product Geometric Perspective |
|-----------------------------------|
| <img width="848" alt="Screenshot 2025-02-11 at 8 13 46 PM" src="https://github.com/user-attachments/assets/70b1e576-b7f8-4ad7-9ba4-ce8d4224601c" /> |

Below are different dot product features based on the angle between the two vectors. 
- If the angle is less than 90 degrees, then the dot product will be positive. 
- If the angle is greater than 90 degrees, then the dot product will be negative. 
- If the angle is at 90 degrees, then the dot product will be 0! This is called **orthogonal**
- if the angle is 0, we call it **collinear**, this means the vectors are on the same line. 


| Dot Product Features Based on The Angle Between the two Vectors |
|-----------------------------------------------------------------|
|  <img width="903" alt="Screenshot 2025-02-11 at 8 21 41 PM" src="https://github.com/user-attachments/assets/054df717-e6b9-4579-b2a3-db1cc6e2bb50" /> |


### Complex Sine Waves

We are going back ti Euler's formulate, which is $`e^{ik} = \cos(k) + i\sin{k}`$. Now what we are going to do is define $`k`$ as a vector of numbers that represents a sine wave, which looks like this $`k = 2 \pi ft + \theta`$. Thus, when we introduce k like this into Euler's formula, we get this notation: $`csw = e^{i(2 \pi ft + \theta)}`$.


| Complex Sine Wave Formula |
|---------------------------|
|  <img width="446" alt="Screenshot 2025-02-11 at 8 31 59 PM" src="https://github.com/user-attachments/assets/7cd5ee52-8d71-4e76-b570-495301134526" /> |


Below we have two parts of the complex sine wave (the cosine part and the sine part). Now they are both identical but one is shifted by $`\pi/2`$. This makes sense because as we mentioned cosine and sine are identical except one is shifted over by exactly $`\pi/2`$, which makes them **orthogonal**. However that is not the best way to plot a complex sine wave because it is a 3D object, which includes time, the real number part, and the imaginary part. Therefore the best way to visualize it is as the second plot below. Essentially this creates like a slinky. Also, typically when working with complex sine waves, we make the phase (`\theta`) equal to 0 in the formula $`k`$- this just makes things easier.  

| Complex Sine Wave in 2D| Complex Sine Wave in 3D|
|------------------------|------------------------|
|  <img width="799" alt="Screenshot 2025-02-11 at 8 41 05 PM" src="https://github.com/user-attachments/assets/ea4c41ee-3744-4611-9de9-5c1421331b75" /> | <img width="799" alt="Screenshot 2025-02-11 at 8 44 24 PM" src="https://github.com/user-attachments/assets/5395b8b4-6747-462d-8123-7b0c7db2d408" /> |


### Complex Dot Product

The **complex do product** involves doing the regular dot product that we know with values that are **complex numbers**. So below we see how vector v complex numbers are being multiplied by the value in the corresponding row of vector w. Then we takes those products and add them to get the dot product value. 

| Complex Dot Product|
|--------------------|
| <img width="1039" alt="Screenshot 2025-02-11 at 9 11 47 PM" src="https://github.com/user-attachments/assets/243f55ec-a775-4d63-a1c9-10f983e9cbb9" /> |


Now then, when you have a real value dot product, you really only have two piece of information. One is the magnitude (how far the value is from zero) and the second is the sign (+/-). Now, in the **complex value dot product**, we can put more information into it, same as we discussed in the **complex number** section. Okay so with this complex dot product, it produces a coordinate in a plane of real and imaginary numbers. The length or distance of this coordinate from the origin is the magnitude. Again, we can calculate the length of this line by using pythagorean theorem, or we can use the formula: $`|z| = (real(z)^{2} + imag(z)^{2})^{1/2}`$. The formula that we have used before (which I like) is that of the product of the dot product and its conjugate, which is noted as: $`|z| = (z * z^{*})^{1/2}`$. The asterisk ($`*`$) above the z indicates its conjugate- this can also be expressed as $`\bar{z}`$.

| Calculating the Magnitude of the Complex Dot Product|
|-----------------------------------------------------|
| <img width="1160" alt="Screenshot 2025-02-11 at 9 18 25 PM" src="https://github.com/user-attachments/assets/8e5b31a5-6964-4901-bfbc-028331ab469e" /> |

The next thing we can calculate is the angle or the phase ($`\theta`$) created by the complex dot product on this plane. It turns out that the tangent of $`\theta`$ is equal to the imaginary number of z divided by the real number of z. Thus taking the inverse tan ($`atan`$) will produce the angle in **radians**

| Computing the angle or phase of the complex dot product |
|---------------------------------------------------------|
|  <img width="1160" alt="Screenshot 2025-02-11 at 9 20 38 PM" src="https://github.com/user-attachments/assets/521aaf00-9225-4885-9cd4-f655c4ff8293" />  | 


### Fourier coefficients

We now know everything we need to know to understand **Fourier coefficients**. Below we have a signal (blue) that can represent EEG data. Our goal essentially is to understand how much do different frequency sine waves contribute to this signal, the contribution is measured by the **dot product**. To do this, we create multiple **complex sine waves (CSW)** of different frequencies and take the dot product of these CSW with the signal. The reason we use complex sine waves (including imaginary sine wave component) instead of regular is because the former is robust to the phase of the signal (if we use regular sine waves and the signal and sine wave are not line up properly then we will not get the outcome we want). In the image below, we can see a sine wave (green dashed) and a representation of its imaginary counter part (). This sine wave looks to be very similar in terms of frequency to the actual signal, so we will expect the dot product for these two to be large. **Important**: for this to work the signal and sine wave must be the same length. Next we do this whole process again with the same signal and a different frequency complex sine wave. In the end we are left with several dot products between the signal and several complex sine waves of different frequencies. 


| dot product of complex sine wave and signal | dot product of complex sine wave and signal2 |
|---------------------------------------------|----------------------------------------------|
| <img width="1237" alt="Screenshot 2025-02-13 at 6 28 04 PM" src="https://github.com/user-attachments/assets/ad0c264c-f6b1-4e50-9554-0d9a17192fd3" /> | <img width="1237" alt="Screenshot 2025-02-13 at 6 29 50 PM" src="https://github.com/user-attachments/assets/25bbd82a-d717-4ffb-b076-42382f5a3845" /> |

Now let's go more in depth to what is occurring in the dot product (geometry). In the plot below we see a figure on the left that represents dimensions of different time points. We start with time point 1, and keep creating lines that represent each time point in the data, all the way to time point_{n}. The axes represent **microvolts**, so what occurs is we have a vector that represents the **magnitude (furthest coordinate from the origin)** of the signal and the magnitude of a CSW. Again these magnitudes represent the microvolts of T1 and T2 for both the signal and CSW. With this information, the dot product can be calculated by multiplying these magnitudes with the angle difference between the vectors. It turns out, this outcome IS THE **Fourier coefficient**. 

Now that we have this **Fourier coefficient**, we can use Euler's formulae $`me^{i_{\theta}}`$ to extract the amplitude and phase of this dot product.

<img width="910" alt="Screenshot 2025-02-13 at 6 44 43 PM" src="https://github.com/user-attachments/assets/a4c5cb47-7380-41ba-89e7-f5d1c80aa1a7" />

So we repeat this process over and over again using CSW of different frequencies to calculate several Fourier coefficients. However, we are limited to how many we can calculate by a) the sampling rate and b) the number of time points in the data. Thus below is pseudo code to how this would work. Unsure how this works as of right now but it will make more sense when we code for it.

| Pseudo code for calculating Fourier Coefficients |
|--------------------------------------------------|
| <img width="680" alt="Screenshot 2025-02-13 at 7 06 51 PM" src="https://github.com/user-attachments/assets/df7f634d-3921-4071-b881-3891edd9c811" /> |





