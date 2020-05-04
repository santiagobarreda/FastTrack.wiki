After installation, make sure you set up the default working directory, and change any settings you want. Most settings can be overridden by the individual function calls. Also, some settings (such as working directory) are remembered across uses. Settings can also be changed by using the "Change settings..." button, or just changing the appropriate line in the settings text file found in the Fast Track directory.

##### Default working folder
The functions will look for sound files in this folder, and write output to this folder.

##### Low cutoff frequency
Lowest analysis frequency that will be considered. Default is 4300 Hz.

##### High cutoff frequency
Highest analysis frequency that will be considered. Default is 7000 Hz.

##### Number of steps
The number of steps to be considered between the low and high analysis frequencies. Default is 12.

##### Number of coefficients
The maximum order of predictors for formant contours. The default is 5, meaning predictors are equivalent to a 5th order polynomial.

##### Maximum plotting frequency
Maximum plotting frequency for spectrograms when images are generated.

##### Time step
analysis time steps, in seconds. Default is 0.002s, meaning that formants are estimated every 2 milliseconds.

##### Tracking method
'burg' for standard LPC tracking, 'robust' for robust tracking.

##### Basis functions
not implemented yet. will be discrete cosine or chebyshev polynomials.

##### Error method
not implemented yet. right now its median absolute deviation. I also plan to include interquartile range and rms. 
