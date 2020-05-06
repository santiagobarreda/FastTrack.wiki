After installation, make sure you set up the default working directory, and change any settings you want, in the 'settings.txt' file in the main Fast Track folder. Make sure there are no trailing spaces and that everything is spelled correctly.  

  * Most settings can be overridden by the individual function calls. Also, some settings (such as working directory) are remembered across uses. 

  * Settings can also be changed by using the "Change settings..." button, or just changing the appropriate line in the settings text file found in the Fast Track directory.


## Settings in the settings.txt file

#### Default working folder
The functions will write output to this folder. For the folder analysis option, Fast Track will look for sounds to analyze in a subfolder called 'sounds', inside this working folder.

#### Low cutoff frequency
The lowest analysis frequency that will be considered. Default is 4800 Hz.

#### High cutoff frequency
The highest analysis frequency that will be considered. Default is 6500 Hz.

#### Number of steps
The number of steps to be considered between the low and high analysis frequencies. Default is 16.

#### Number of coefficients
The maximum order of predictors for formant contours. The default is 5, meaning predictors are equivalent to a 5th order polynomial.

<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_1.png?raw=true" width=260>
<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_2.png?raw=true" width=260>
<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_3.png?raw=true" width=260>
<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_4.png?raw=true" width=260>
<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_5.png?raw=true" width=260>
<img src="https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_winner_6.png?raw=true" width=260>

#### Maximum plotting frequency
Maximum plotting frequency for spectrograms when images are generated.

#### Time step
Analysis time steps, in seconds. Default is 0.002s, meaning that formants are estimated every 2 milliseconds. This should be low enough to result in enough samples to allow for modelling of formant contours. 

#### Tracking method
'burg' for standard LPC tracking, 'robust' for robust tracking.

#### Basis functions
'dct' for discrete cosine transform, 'polynomial' for Chebyshev polynomials (coming soon).

#### Error method
Right now it only uses the median absolute deviation in residuals, and each formant is weighted equally.  
