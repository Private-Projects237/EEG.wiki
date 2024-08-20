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
