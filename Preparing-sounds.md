
### Each File Should Contain a Single Segment

Fast Track is intended to analyze sound files that contain only a single vowel sound, or vowel nucleus. 

The method used to pick the best analysis assumes that formants exist and are continuous throughout the recording. As a result, Fast Track can also be used to analyze sound files that contain sequences of sonorants and vowels, or potentially other sounds, provided that these feature formants without discontinuities, and that the order of the regression analysis is large enough to adequately represent the movement of the formants in the interval. 

If files feature portions where no formants are to be found, results may be unpredictable and bad, since they will be based on the 'best' formant tracks across sections with no formants.  

&nbsp;
&nbsp;
### Praat Window Length Behavior

One thing to keep in mind is that Praat will (somewhat) [secretly use an analysis window that is twice as long as the one you specify] (http://www.fon.hum.uva.nl/praat/manual/Sound__To_Formant__burg____.html):

"Window length (s)
the effective duration of the analysis window, in seconds. The actual length is twice this value, because Praat uses a Gaussian-like analysis window with sidelobes below -120 dB. For instance, if the Window length is 0.025 seconds, the actual Gaussian window duration is 0.050 seconds."

This means that if use a window length of 25 ms, you are actually using a 50 ms window. At the moment Fast Track only uses 25 ms anlyses (50 ms windows), but if this parameter were changed, padding would have to change accordingly.

&nbsp;
&nbsp;
### Buffering Sound Files

A formant analysis can never extend from time 0 to time x (for a sound that is x milliseconds long), because of the length of the window used to carry out an analysis. If the analysis window is 50 ms long, that means that formant estimates will extend from 25 ms (windowlength/2) to x-25 ms. 

Fast Track offers a few ways to deal with this. 

1) Accept the limited measurements. You analyze what you have, and lose the tracks at the edges of the sounds. Often the people are not interested in measurements at the edges of vowels anyways. 

2) Use the tools in Fast Track to pad sound files during extraction. Fast Track has several tools that help extract sounds from larger contexts using TextGrids. These can automatically extract sounds with windowlength/2 worth of padding, using the original sound. For example, if the vowel sound originally started at 325 ms, the sound is extracted starting at 300 ms, making that first formant estimate at 325 ms correspond to the point of interest for the researcher.  

3) Pad sounds with silence. In some cases users may want measurements right up to the edges of the sound, but may not want to pad with the original context. In these cases, Fast Track includes a tool that allows for a specified amount of silence to be added to a set of sound files in batch. 
