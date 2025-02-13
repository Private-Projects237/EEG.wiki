# Overview

There are three equations we need to become familiar with since they will be used over and over again throughout the course.


## Sine Wave

$`Asin(2\pi ft+\theta)`$

Where:
- *A* is the amplitude
- *f* is the frequency
- $`\theta`$ is the phase


**Frequency** refers to the number of cycles (oscillations) within some unit of time (typically this is 1 second). **Phase** is added to the equation and it refers to a global shift to the right or to the left. Down below we have a wave with a phase of 0 and another with a phase of pi/2. This is important because this phase shift represents the name, with the first being a "sine" and the bottom being a "cosine". Both are orthogonal meaning they are maximally uncorrelated. **Amplitude** represents the height of a wave at half the distance between the peak and the ____. For amplitude, we see that it is not going to be exactly constant because we expect fluctuation in oscillation over time- thus amplitudes tend to represent averages. 

| Frequency | Phase | Amplitude|     
|-----------|-------|----------|
|<img width="400" alt="Screenshot 2025-02-07 at 2 49 37 PM" src="https://github.com/user-attachments/assets/4e450770-b229-4973-94b7-cae94e3ad968" />| <img width="540" alt="Screenshot 2025-02-07 at 2 50 20 PM" src="https://github.com/user-attachments/assets/fca1042a-2834-4210-8638-2e9aa2be350b" /> | <img width="600" alt="Screenshot 2025-02-07 at 2 53 16 PM" src="https://github.com/user-attachments/assets/c11c9aec-0419-4650-9b21-b273c20c3e91" />|


## Gaussian

$`e^{-t^{2}/(2s^{2})}`$

"*ee to the minus tee squared over two ess squared*"

We are basically creating bell curves. Below we have other ways of writing out the same formula for above. For the first cell, this formula includes an amplitude (which is typically just set to 1) and time/center point at peak (which is typically set to 0). The time/center point really just allows you to shift the curve left or right. The last approach introduces **full width at half maximum**- represents as *h*. So now we can specify the width of the curve!


| Gaussian Equation (2)| Gaussian Equation (3) |
|----------------------|-----------------------|
<img width="672" alt="Screenshot 2025-02-07 at 2 58 00 PM" src="https://github.com/user-attachments/assets/d22de51a-57e5-455f-a456-e6d4f15ac70e" /> | <img width="672" alt="Screenshot 2025-02-07 at 3 04 39 PM" src="https://github.com/user-attachments/assets/4d4ffb5e-870e-48d4-9294-c31fda9fd801" /> |

## Euler's formula

$`Me^{ik} = M(cos(k) + isin(k))`$

"*Em ee to the eye kay equals em cosine kay plus eye sine kay*"

The idea for Euler's formula is to describe a vector in a complex plane where M describes the distance away from the origin and k is the angle.


# MATLAB Code

## Creating a simple sine wave

We can create a simple wave with the code below. Let's quickly review what each variable is doing. We start out with five variables: freq, srate, time, ampl, f. From these variables, only time is a vector made up of 2,001 elements. This vector contains the values -1 to +1 at increments of .001. 

We can then use these five parameters and multiply them to create a sine wave- specifically by following this formula from above. 

$`Asin(2\pi ft+\theta)`$

Where:
- *A* is the amplitude
- *f* is the frequency
- $`\theta`$ is the phase

Afterwards we can just plot this to confirm that we created a sine wave.

```
% define some variables
freq  = 2;    % frequency in Hz
srate = 1000; % sampling rate in Hz
time  = -1:1/srate:1; % time vector in seconds
ampl  = 2;
phas  = pi/3;

% now create the sinewave
sinewave = ampl*sin(2*pi*freq*time + phas);

% now plot it!
figure(1), clf
plot(time, sinewave)

% optional prettification of the plot
set(gca,'xlim',[-1.1 1.1],'ylim',[-1.1 1.1]*ampl); 
xlabel('Time (ms)')
title('My first sine wave plot! Mom will be so proud!')
```

| plotting sine wave|
|-------------------|
| <img width="558" alt="Screenshot 2025-02-07 at 3 16 34 PM" src="https://github.com/user-attachments/assets/dc2c0cff-9a95-465d-88ed-d527fe05510d" /> |


## Creating a sine wave comprised of multiple frequencies 

So now what we can do is create several sine waves and then sum them up to see what that does. Not surprisingly, doing this creates a more complicated sine wave. This is good to know because real data looks like complicated sine waves in which we can try to decompose. The other figure shows exactly what the sine waves look like that make up the complicated one. Notice below again we start with five variables: srate, frex, amplit, phases, time. Notice with these five variables we can create different sine waves, especially since 'frex', 'amplit' and 'phases' each have different values that will be used when creating the sine waves.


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


% now we loop through frequencies and create sine waves
sine_waves = zeros(length(frex),length(time));
for fi=1:length(frex)
    sine_waves(fi,:) = amplit(fi) * sin(2*pi*time*frex(fi) + phases(fi));
end

% now plot the result
figure(2), clf
plot(time,sum(sine_waves))
title('sum of sine waves')
xlabel('Time (s)'), ylabel('Amplitude (arb. units)')


% now plot each wave separately
figure(3), clf
for fi=1:length(frex)
    subplot(length(frex),1,fi)
    plot(time, sine_waves(fi,:))
    axis([ time([1 end]) -max(amplit) max(amplit) ])
end
```

| Complicated Sine Wave from Sum| All Sine Waves Before Sum  |
|-------------------------------|----------------------------|
| <img width="558" alt="Screenshot 2025-02-07 at 3 25 37 PM" src="https://github.com/user-attachments/assets/337f8774-ee47-4d0a-b5bf-957b8c52f498" />  | <img width="558" alt="Screenshot 2025-02-07 at 3 25 59 PM" src="https://github.com/user-attachments/assets/055479a3-4b56-4de6-98d8-8df1330fd41a" /> |


## Creating a Gaussian wave

Now we are going to create a Gaussian wave. To do this we will use this formula down below:

$`e^\frac{{-4ln(2)t^{2}}}{h^{2}}`$

We are using 5 parameters just like before, they are: srate, time, ptime, ampl, fwhm. We can use these parameters to create a Gaussian wave with the formulate from above. The 'e' just means to exponentiate whatever it is associated with. The natural log of 2 can be written in code as `log(2)`. The time vector needs to be subtracted by the time in which the peak of the amplitude is present (idk). Lastly, *h* represents the full width at half maximum value- so that is what we wrote in the code. There is other code added which I don't think is super important but it graphs where those half way points are in the Gaussian distribution.

```
% simulation parameters
srate = 1000;
time  = -2:1/srate:2;
ptime = 1;  % peak time 
ampl  = 45; % amplitude
fwhm  = .9;

% Gaussian
gwin = ampl * exp( -(4*log(2)*(time-ptime).^2) / fwhm^2);

% empirical FWHM
gwinN   = gwin./max(gwin); % N for normalize
midp    = dsearchn(time',ptime);
pst5    = midp-1+dsearchn(gwinN(midp:end)',.5);
pre5    = dsearchn(gwinN(1:midp)',.5);
empfwhm = time(pst5) - time(pre5);


figure(3), clf, hold on
plot(time,gwin,'k','linew',2)
plot(time([pre5 pst5]),gwin([pre5 pst5]),'ro--','markerfacecolor','k')
plot(time([pre5 pre5]),[0 gwin(pre5)],'r:')
plot(time([pst5 pst5]),[0 gwin(pst5)],'r:')
title([ 'Requested FWHM: ' num2str(fwhm) 's, empirical FWHM: ' num2str(empfwhm) 's' ])
xlabel('Time (s)'), ylabel('Amplitude')
```

| Gaussian distribution|
|----------------------|
|<img width="558" alt="Screenshot 2025-02-07 at 3 45 27 PM" src="https://github.com/user-attachments/assets/cacbd5e3-2f11-40fd-b292-e71a99eeb97d" /> |

## Creating Euler's Formula

So here we get the polar plane and a magnitude of 2.4. 'meik' is a complex number made up of a real number and an imaginary number. We use the magnitude and phase to create the plot on the left- on the right we have the real and imaginary number to create the same coordinate.

```
M = 2.4;
k = 3*pi/4;

meik = M*exp(1i*k);

figure(4), clf
subplot(121)
polar([0 M],[0 k],'r'), hold on
polar(M,k,'ro')
title('Polar plane')


subplot(122), hold on
plot(meik,'ro')
plot(real(meik),imag(meik),'gs')
axis([-1 1 -1 1]*abs(meik))
axis square
xlabel('Real'), ylabel('Imag')
grid on
title('Cartesian (rectangular) plane')
```

| Polar Plane |
|-------------|
| <img width="558" alt="Screenshot 2025-02-07 at 6 35 12 PM" src="https://github.com/user-attachments/assets/4c870f82-be5e-4ae7-be6d-a485be9e3d81" /> |
