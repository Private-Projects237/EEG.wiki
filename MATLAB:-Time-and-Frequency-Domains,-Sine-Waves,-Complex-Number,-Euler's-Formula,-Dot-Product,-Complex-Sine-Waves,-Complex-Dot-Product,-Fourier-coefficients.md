# Overview

Review the code to create sine waves and other stuff.


### Sine waves and their parameters

Here we will be covering how to create sine waves of different frequencies. We start by specifying the following parameters: sampling rate (`srate`), frequencies (`frex`), amplitudes (`amplit`), phases (`phases`) and a time vector (`time`). After this has been specified, we can use a for loop to create these signals and save them into a matrix. We can then plot these sine waves independently by plotting the data from each row or we can plot a sum of these sine waves. 


```
% define a sampling rate
srate = 1000;

% list some frequencies
frex = [ 3   10   5   15   35 ];

% list some random amplitudes... make sure there are the same number of
% amplitudes as there are frequencies!
amplit = [ 5   15   10   5   7 ];

% phases... list some random numbers between -pi and pi
phases = [  pi/7  pi/8  pi  pi/2  -pi/4 ];

% define time...
time = -1:1/srate:1;


% now loop through frequencies and create sine waves
sine_waves = zeros(length(frex),length(time));
for fi=1:length(frex)
    sine_waves(fi,:) = amplit(fi) * sin(2*pi*time*frex(fi) + phases(fi));
end


%%% now plot
figure(1), clf

for sinei=1:length(amplit)
    subplot(length(amplit),1,sinei)

    % should be one sine wave per subplot
    plot(time,sine_waves(sinei,:),'k')
end

figure(2), clf
subplot(211)
plot(time,sum(sine_waves,1),'k')
xlabel('Time (s)')
```

| Plotting sine waves individually | Plotting the `sum` of the sine waves|
|----------------------------------|-------------------------------------|
|  <img width="550" alt="Screenshot 2025-02-13 at 7 13 51 PM" src="https://github.com/user-attachments/assets/493ca6fa-8272-4003-9df9-22ead4e3a9ac" /> |  <img width="550" alt="Screenshot 2025-02-13 at 7 14 10 PM" src="https://github.com/user-attachments/assets/0b849fd4-bf97-401b-bffa-7460859b5801" /> |


### Complex numbers and Euler's formula

The code below seems really long but overall this is pretty straight forward. Complex numbers indicate the sum of a real number with an imaginary number (e.g. `3+4i`). This notation is keeps the values separate, meaning they never get summed into one value. There are several different ways to make complex numbers in MATLAB, we will keep with taking a value and multiplying it by `1i` and avoid multiplying it by `i`, since if `i` gets overwritten then our outputs will be all wrong. If we wanted to plot a complex number, essentially we do so by pretending by values are real numbers. We can index the real part of the complex number by using `real()` and we can index the imaginary part by using `imag()`. 

Moving on, Euler's formula is : $`me^{ik} = m(\cos(k) + i\sin(k))`$. For our purposes, we only care about the part that is left of the equal sign. We can use the parameters: amplitude (`m`) and phase (`k`) to create the complex number we want. Again, the output from this is a **complex number**, which ties this back to why we discussed complex number in the section above. The take away here is how we can obtain the magnitude and phase/angle of this complex number. The easiest approach to extract the amplitude is by using the `abs()` function and for the phase we can use the `angle()` formula. We also have code for plots that help illustrate all of this- this is more for quality control. 

```
% several ways to create a complex number
z = 4 + 3i;
z = 4 + 3*1i;
z = 4 + 3*sqrt(-1);
z = complex(4,3);

disp([ 'Real part is ' num2str(real(z)) ' and imaginary part is ' num2str(imag(z)) '.'])


% beware of a common programming error:
i = 2; 
zz = 4 + 3*i;

% note that it's not possible to set li to a variable
1i = 2;


% plot the complex number
figure(3), clf
plot(real(z), imag(z), 's', 'MarkerSize', 12, 'MarkerFaceColor', 'k')

% make the plot look nicer
set(gca, 'xlim', [-5 5], 'ylim', [-5 5])
grid on, hold on, axis square
plot(get(gca, 'xlim'), [0 0], 'k', 'linew', 2)
plot([0 0], get(gca, 'ylim'), 'k', 'LineWidth', 2)
xlabel('Real axis')
ylabel('Imaginary axis')
title([ 'Number (' num2str(real(z)) ' ' num2str(imag(z)) 'i) on the complex plane' ])

% % Euler's formula and the complex plane

% use Euler's formula to plot vectors
m = 4;
k = pi/3;
compnum = m*exp( 1i*k );

% extract magnitude and angle
mag = sqrt( real(compnum)^2 + imag(compnum)^2);
mag = sqrt(compnum * conj(compnum)); % another approach
mag = abs(compnum); % easier way
phs = angle(compnum); % equals to pi/3


% plot a red dot in the complex plane corresponding to
% real (x-axis) and imaginary (y-axis) parts of the number
figure(4), clf
plot([0 real(compnum)], [0 imag(compnum)], 'ro', 'Linew', 2, 'markersize', 10, 'markerfacecolor', 'r')

% make plot look nicer
set(gca, 'xlim', [-5 5], 'ylim', [-5 5])
grid on, hold on, axis square
plot(get(gca,'xlim'),[0 0],'k','linew', 2)
plot([0 0], get(gca, 'ylim'),'k','Linew', 2)
xlabel('Real axis')
ylabel('Imaginary axis')

% draw a line using polar notation
h = polar([0 phs], [0 mag], 'r');
set(h,'linewidth',2)

% also draw a unit circle
x = linspace(-pi,pi,100);
h = plot(cos(x), sin(x));
set(h,'color',[1 1 1]*.7) % light gray

% title
title([ 'Rectangular: [' num2str(real(compnum)) ' ' num2str(imag(compnum)) 'i ], '...
    'Polar: ' num2str(mag) 'e^[i' num2str(phs) ']'])
```

| Plotting a Complex Number | Plotting A Complex Number with Amplitude and Phase Information (Euler's) |
|---------------------------|----------|
| <img width="550" alt="Screenshot 2025-02-13 at 7 36 08 PM" src="https://github.com/user-attachments/assets/f7f17f34-ddb9-4fe1-908b-2516af41ed36" /> | <img width="550" alt="Screenshot 2025-02-13 at 7 36 34 PM" src="https://github.com/user-attachments/assets/3e5322c7-e4db-47bd-95f1-cc481eb77ef3" />  |

An important thing about the graph on the right. As the title mentions, we were able to take the complex number (2 3.4641i) and extract its amplitude (`abs()`) and its angle (`angle()`) and use that to create the line that is running through the two points!

### The dot product and sine waves

First I will start by explaining what the code is doing in detail. Afterwards I will describe what the consequence is for change the phase of the **signal (fake EEG data from a channel)**l. Starting with the code, we can do the dot product in two ways. The first is using **element wise multiplication**, meaning that each corresponding element between two vectors get multiplied together (`.*`) followed by taking the sum of these products. The other approach is to simply use `dot()`. The next part of the code is creating a signal (predefine sinusoid wave that has a Gaussian taper). This is done by creating a sine wave and using element wise multiplication (`.*`) with a Gaussian wave. The outcome is that we create a cool transient squiggly signal. Anyway, afterwards we create a for loop that has 17 iterations (one for each value of `sinefex`). A sine wave of a specified frequency is created in each iteration and then the dot product is computed from this sine wave and the fixed signal. These dot products are saved in a vector, HOWEVER, we need to **normalize** them! Remember, the dot product is element wise multiplication between two vectors of the same length that then get summed. This means that the longer the vectors are, the more likely their dot product will be larger just because it has more numbers (it is a sum score). Thus to make the comparison fair, we can divide this sum by the total number of elements in the vector, this is what **normalization** in this context means.

Now then, plotting the normalized dot product of the signal and different frequency sine waves is similar to running Fourier transform. This is because the values from the dot product tell us (kinda) what frequencies the signal is made up of (what the amplitude is for different frequency sine waves aka the composition). HOWEVER, there is a huge limitation here sine our signal is a **real sine wave**! The limitation is that if we change the phase of our signal, then the dot product from multiple frequency sine waves will NOT WORK! They must be aligned perfectly or else this fails. Luckily, this is not an issue for **complex sine waves**. Thus the additional plots show how the dot product fails when phase is changed to '2*pi/4' and '4*pi/4'.


```
% create two vectors
v1 = [ 2 4 2 1 5 3 1 ];
v2 = [ 4 2 2 -3 2 5 5 ];

% two (among other) ways to create the dot product
dp1 = sum(v1.*v2);
dp2 = dot(v1,v2);


% % the dot product with sine waves

% % % In this section, you will create a signal (wavelet)
%   and then compute the dot product between that signal
%   and a series of sine waves.

% phase of signal
theta = 1*pi/4;

% simulation parameters
srate = 1000;
time = - 1:1/srate:1;

% here is the signal (don't change this line)
signal = sin(2*pi*5*time + theta) .* exp( (-time.^2) /.1);

% sine wave frequencies (Hz)
sinefrex = 2:.5:10;

% plot signal
figure(4), clf 
subplot(211)
plot(time, signal, 'k', 'linew', 3)
xlabel('Time (sex.)'), ylabel('Amplitude (a.u)')
title('Signal')


dps = zeros(size(sinefrex));
for fi=1:length(dps)

    % create a real-valued sine wave. Note that the amplitude should be 1
    % and the phase should be 0
    sinew = sin( 2*pi*sinefrex(fi)*time);


    % compute the dot product between sine wave and signal
    % normalize by the number of time points
    dps(fi) = dot(sinew, signal) / length(time);
end

% and plot
subplot(212)
stem(sinefrex, dps, 'k', 'linew', 3, 'markersize', 10, 'markerfacecolor', 'k')
set(gca, 'xlim', [sinefrex(1)-.5 sinefrex(end)+ .5], 'ylim',[-.2 .2])
xlabel('Sine wave frequency (Hz)')
ylabel('Dot product (signed magnitude')
title(['Dot product of signal and sine waves (' num2str(theta) ' rad. offset'])
```

| Signal and dot product of signal and sine waves | Signal2 and dot product of signal and sine waves |Signal3 and dot product of signal and sine waves |
|-------------------------------------------------|--------------------------------------------------|-----------|
| <img width="550" alt="Screenshot 2025-02-13 at 8 08 43 PM" src="https://github.com/user-attachments/assets/2d7a1bdc-d342-4326-b163-f7d292866f37" /> | <img width="550" alt="Screenshot 2025-02-13 at 8 14 42 PM" src="https://github.com/user-attachments/assets/ff1f2024-6564-465d-a12b-74ab70613264" /> | <img width="550" alt="Screenshot 2025-02-13 at 8 15 40 PM" src="https://github.com/user-attachments/assets/e57cd0aa-4329-4abc-8f25-14ab026dcf14" /> |

### Complex sine waves

This section is extremely straight forward. Again we start with five parameters to create a sine wave: sample rate (`srate`), time vector (`time`), frequency (`freq`), amplitude (`ampl`), and phase (`phase`). Next we create a **complex sine wave (CSW)** using Euler's formula. Again, Euler's formula is: $`me^{ik} = m(\cos(k)+i\sin(k))`$, where $`m`$ is equal to the amplitude and $`k`$ is equal to the angle aka radians. HOWEVER, now we will use Euler's formula to create a CSW by converting k into the inner parameters of a sine wave: $`me^{i(2\pi ft+ \theta)} = m(\cos(2\pi ft +\theta)+i\sin(2\pi ft +\theta))`$. What is a CSW? Essentially it's a **vector of complex numbers**. We can then use the `real()` and `imag()` functions to index the real numbers and the imaginary numbers separately from the vector and plot both, which was done in the first figure below. However, it's 2D representation is not that accurate. So we can also graph it as 3D by 

```
% general simulation parameters
srate = 500;
time = 0:1/srate:2-1/srate;

% sine wave parameters
freq = 5; % frequency in Hz
ampl = 2; % amplitude in a.u.
phase = pi/3; % phase in radians

% generate the complex sine wave. Note that exp(x) means e^x
csw = ampl*exp( 1i*(2*pi*freq*time + phase) );


% plot in 2D
figure(5), clf
subplot(211)
plot(time, real(csw), time, imag(csw), 'linew', 2)
xlabel('Time (sec.)'), ylabel('Amplitude')
title('Complex sine wave projections')
legend(['real';'imag'])


% plot in 3D
subplot(212)
plot3(time, real(csw), imag(csw), 'k', 'linew', 3)
xlabel('Time (sec.)'), ylabel('real part'), zlabel('imag. part')
axis square
rotate3d on

```
| 2D and 3D Complex Sine Wave |
|-----------------------------|
| <img width="550" alt="Screenshot 2025-02-13 at 8 38 54 PM" src="https://github.com/user-attachments/assets/91eaf5c2-3084-4dfd-a063-0afa2ce1f263" /> |


### Complex dot product

There are going to be two sections to the code. The first section is going to be describing taking the **dot product** between the signal and a complex sine wave (CSW). The second session is going to be explaining why we get the outcome that we do. For **section 1**, you will notice this is nearly the exact same code that was used for the 'The dot product and sine waves' section. However, this time we will be using Euler's formula: $`me^{i(2\pi ft+ \theta)} = m(\cos(2\pi ft +\theta)+i\sin(2\pi ft +\theta))`$ to create CSW as discussed in the section above. What is cool about this is now when we use different phases for our signal, we are still able to get the same dot product outcome! Thus, by using CSW, the phase of the signal no longer influences whether the dot product outcome will be reliable or not, it will always be reliable (robust)! Additionally, the dot product of a CSW and the signal produces a **complex number** (this makes sense since the CSW is a vector of complex numbers). Thus there are a couple of things to note. The first is that we need to **normalize** this outcome by dividing it by the number of time points (length of the vector) and the second is that when we plot this, we are only interested in the **magnitude** portion of the complex number, thus we need to use `abs()`. 


```
% Section 1

% two vectors
v1 = [ 3i 4 5 -3i];
v2 = [ -3i 1i 1 0];

% notice the dot product is a complex number
sum(v1.*v2)

% phase of signal
theta = 1*pi/4;


% simulation parameters
srate = 1000;
time = - 1:1/srate:1;


% here is the signal (don't change this line)
signal = sin(2*pi*5*time + theta) .* exp( (-time.^2) /.1);

% sine wave frequencies (Hz)
sinefrex = 2:.5:10;



% plot signal
figure(4), clf 
subplot(211)
plot(time, signal, 'k', 'linew', 3)
xlabel('Time (sex.)'), ylabel('Amplitude (a.u)')
title('Signal')


dps = zeros(size(sinefrex));
for fi=1:length(dps)

    % create a COMPLEX-VALUED sine wave. Note that the amplitude should be 1
    % and the phase should be 0
    csw = exp( 1i*2*pi*time*sinefrex(fi) );


    % compute the dot product between sine wave and signal
    % normalize by the number of time points
    dps(fi) = dot(csw, signal) / length(signal);
end

% and plot
subplot(212)
stem(sinefrex, abs(dps), 'k', 'linew', 3, 'markersize', 10, 'markerfacecolor', 'k')
set(gca, 'xlim', [sinefrex(1)-.5 sinefrex(end)+ .5], 'ylim',[-.2 .2])
xlabel('Sine wave frequency (Hz)')
ylabel('Dot product (signed magnitude')
title(['Dot product of signal and sine waves (' num2str(theta) ' rad. offset'])
```

| `1*pi/4` | `2*pi/4` | `4*pi/4` |
|----------|----------|----------|
| <img width="550" alt="Screenshot 2025-02-13 at 8 49 26 PM" src="https://github.com/user-attachments/assets/8c883976-f619-4ad2-b0fe-30509fdab3e5" /> | <img width="550" alt="Screenshot 2025-02-13 at 8 50 05 PM" src="https://github.com/user-attachments/assets/6f25708f-8ba7-4bf4-8795-4c43c88971e2" /> | <img width="550" alt="Screenshot 2025-02-13 at 8 50 51 PM" src="https://github.com/user-attachments/assets/4bad6760-4c22-4f93-9d98-800029e3e428" /> |


For this second section I am going to be giving more of my interpretation about what is going on. The main focus are the bottom two plots rather than the one above. Essentially, this is a movie that shows you the coordinates of the dot product in the complex plane (left) and in the real number plane (right). Essentially, we can see the consequence of how these coordinates shift around this plane as a result of the **phase of the signal**. As we remember, the magnitude of these coordinates is calculated as its distance from the origin. We see that in the complex plane, no matter what the phase of the signal is, it stays exactly the same distance from the origin. However, in the real number plane, this is not the case. Thus this shows why using **complex sine waves** for dot products produces magnitude that are robust to the phase of the signal. 

```
% % A movie showing why complex sine waves are phase-invariate
csw = exp( 1i*2*pi*5*time );
rsw = cos(    2*pi*5*time );


% specify range of phase offsets for signal
phases = linspace(0, 7*pi/2, 100);


% setup the plot
figure(6), clf
subplot(223)
ch = plot(0,0,'ro','linew',2,'markersize',10,'markerfacecolor','k')
set(gca, 'xlim', [-.2 .2],'ylim',[-.2 .2])
grid on, hold on, axis square
plot(get(gca,'xlim'), [0 0], 'k', 'linew', 2)
plot([0 0], get(gca,'ylim'), 'k','LineWidth',2)
xlabel('Cosine axis')
ylabel('Sine axis')
title('Complex plane')

% and then setup the plot for the real-dot product axis
subplot(224)
rh = plot(0,0,'ro','linew',2,'markersize',10,'markerfacecolor','k')
set(gca,'xlim',[-.2 .2],'ylim',[-.2 .2],'ytick',[])
grid on, hold on, axis square
plot(get(gca,'xlim'),[0 0],'k','linew',2)
plot([0 0], get(gca,'ylim'),'k','linew',2)
xlabel('Real axis')
title('Real number line')


for phi=1:length(phases)

    % create signal
    signal = sin(2*pi*5*time + phases(phi)) .* exp( (-time.^2) / .1);

    % compute complex dot product
    cdp = sum( signal.*csw ) / length(time);

    % compute real-valued dot product
    rdp = sum( signal.*rsw ) / length(time);

    % plot signal and real part of sine wave
    subplot(211)
    plot(time,signal, time,rsw,'linew',2)
    title('Signal and sine wave over time')

    % plot complex dot product
    subplot(223)
    set(ch,'XData',real(cdp),'YData',imag(cdp))

    % draw normal dot product
    subplot(224)
    set(rh,'XData',rdp)

    % wait a bit
    pause(.1)
end

```

| Complex plane vs Real number plane|
|-----------------------------------|
|  <img width="550" alt="Screenshot 2025-02-13 at 9 29 23 PM" src="https://github.com/user-attachments/assets/3c60a6bf-3735-4951-8712-57906623c69c" /> |


### The discrete-time Fourier transform

For this section we are actually running the **discrete Fourier transform** and the **fast Fourier transform**. This builds on information that we learned in the previous sections but there is a bit of a twist. This section is broken down into two parts, with the first part of the code explaining in detail the discrete Fourier transform just to have a sense of what is going on and the second part goes directly into the fast Fourier transform which is the fastest way to calculate the static power spectrum and requires the least amount of code. 

For the first section we start by building a signal (which we will be using for the second part as well). As mentioned multiple times, we are building a complex sine signal by using the parameters: sampling rate (`srate`), frequencies (`frex`), amplitude (`amplit`), time vector (`time`), and for phase we will keep it at 0 for now. As we learned above, to create a complex sine wave we would need to use Euler's formula and insert these parameters into the 'k' variable. HOWEVER, we are now going to do something different where we modify Euler's formula slightly by making the exponent **negative**. Additionally, the frequencies that create this complex sine wave must be specified in a specific way, unlike above where we chose some range seemingly random. Here the vector of frequencies length is equal to the number of time points in the vector, it starts at the value 0, and each value increases by 1 frequency. Additionally we use a new time vector to crease these complex sine waves which we called `fourierTime`. This time vector is the same length as the signal time vector but its max value is always 1! After creating these **complex Fourier sine waves** we use the dot product with them and the signal. This produces Fourier coefficients (complex numbers) in which we can extract the magnitude and phase information. Additionally, these complex numbers correspond to this vector of frequencies: `frequencies = linspace(0,nyquist,floor(N/2)+1)`. This will always be the case any time discrete Fourier transform or fast Fourier transform is done. Lastly, two **normalization** techniques are required to obtain the correct magnitudes. The first (which we are aware of) is to divide the Fourier coefficients by the length of the signal. Again, these coefficients are created by using the **dot product**, which is the sum of element wise multiplication. Thus we need to divide by the length of the signal to get an idea of what the average element wise multiplication is. Next, this is not explain in detail but the magnitude of the signal (obtained by using `abs()` on the Fourier coefficients) must be multiplied by the value 2. 

```
% generate multi-component sine wave (exactly as before)

% define a sampling rate
srate = 1000;

% some parameters
frex   = [ 3   10   5   15   35 ];
amplit = [ 5   15   10   5   7 ];

% define time...
time = -1:1/srate:1;

% now loop through frequencies and create sine waves
signal = zeros(1,length(time));
for fi=1:length(frex)
    signal = signal + amplit(fi)*sin(2*pi*time*frex(fi));
end


% The Fourier transform in a loop

%%% The goal of this section of code is to implement
%   the Fourier transform in a loop, as described in lecture.

N = length(signal); % length of sequence
fourierTime = (0:N-1)/N; % "time" used for sine waves
nyquist = srate/2; % Nyquist frequency -- the highest frequency you can measure in the data


% initialize Fourier output matrix
fourierCoefs = zeros(size(signal));

% loop over frequencies (SLOW)
for fi=1:N

    % create complex-valued sine wave for this frequency
    fourierSine = exp( -1i*2*pi*fourierTime*(fi-1) );

    % compute dot product between sine wave and signal (created in the previous cell)
    fourierCoefs(fi) = dot(fourierSine,signal);

end

% scale Fourier coefficients to original scale
fourierCoefs = fourierCoefs / N;

% These are the actual frequencies in Hz that will be returned by the
% Fourier transform. The number of unique frequencies we can measure is
% exactly 1/2 of the number of data points in the time series (plus DC).
frequencies = linspace(0,nyquist,floor(N/2)+1);



figure(7), clf
subplot(221)
plot(real(exp( -2*pi*1i*(10).*fourierTime )))
xlabel('time (a.u.)'), ylabel('Amplitude')
title('One sine wave from the FT (real part)')

subplot(222)
plot(signal)
title('Data')

subplot(212)
plot(frequencies,abs(fourierCoefs(1:length(frequencies)))*2,'*-')
xlabel('Frequency (Hz)')
ylabel('Amplitude (\muV)')
title('Amplitude spectrum derived from discrete Fourier transform')
```

Above we described the discrete Fourier transform but in practice we should be using the fast Fourier transform (fft). It is extremly easy to use as well. We just use the function (`fft()`) on the signal and it instantly produces the fourier Coefficients, however, now we have an idea of what is going on in the background from the information above. Then we follow the same steps as above by normalizing the coefficients by dividing each one by the length of the signal and then multiplying the magnitude (`abs()`) by two. Additionally we still use the same vector of frequencies to understand what magnitude corresponds to which frequency: `frequencies = linspace(0,nyquist,floor(N/2)+1)`.     

```
% The fast-Fourier transform (FFT)

%%% The "slow" FT is important to understand and see implemented,
%   but in practice you should always use the FFT.
%   In this code you will see that they produce the same results.

% Compute fourier transform and scale
fourierCoefsF = fft(signal) / N;

subplot(212), hold on
plot(frequencies,abs(fourierCoefsF(1:length(frequencies)))*2,'ro')
set(gca,'xlim',[0 40])
```