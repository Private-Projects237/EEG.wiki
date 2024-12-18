# Overview

When recording EEG data, it is inevitable that you will be collecting signals related to brain activity and signals that are not brain based. The question then becomes how can we arrive to data that strictly represents brain based signals. A widely used approach is to use independent component analysis (ICA). This technique is able to separate independent sources from a signal and it's also known as a *blind source separation* technique. For this technique to work, you will need more than one sensor, for example in EEG we will need more than one channel. With this, we can 'extract original signals from mixtures of signals'. 

This technique did not get known until 1994 and has been used for many applications such as images, stock markets, and sounds. ICA is considered to be an 'extension' of *principle component analysis*, what makes it different is that ICA is more focused on higher-order statistics like kurtosis. With this distinction, PCA is used more for finding uncorrelated components while ICA finds independent components. 





