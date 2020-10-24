***
**[New functionality as of 10/24/2020, please update!!]**
***

### Analyzing a sound
 
  1) Select *Sound* object in Praat.  

  2) Select the "Fast Track > Track Sound..." button. This will open up a menu and an Editor window for that sound. 

<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_1.png?raw=true" width = 85%><br></p>

  3) Determine what you want to track (**red arrow**). By default, the section selected in the editor window is analyzed (this requires you to select a part before analysis). The entire sound may also be tracked.  

  4) Determine what you want to write out (**green arrow**). The most useful thing to return are Formant objects, [which allow you to edit formant tracks](https://github.com/santiagobarreda/FastTrack/wiki/Editing-tracks), and Table objects, which allow you to plot your analyses.  

  5) Determine your desired analysis settings and hit 'Ok' or 'Apply' (**blue arrow**). Apply keeps the menu window open for repeated analyses. For more information about analysis settings see [this page](https://github.com/santiagobarreda/FastTrack/wiki/getting-a-good-analysis) and [this page](https://github.com/santiagobarreda/FastTrack/wiki/Options). 
 
<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_2.png?raw=true" width = 85%></p>

The result is presented in the draw window. Notice that the spectrogram view window is reproduced, and formants are drawn (and estimated) only for the selection. 

<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_3.png?raw=true" width = 85%></p>


### Plotting a formant track

I want to make a vowel plot from the formant track below:

<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_3.png?raw=true" width = 85%></p>
 
  1)  Select *Table* object in Praat.  

  2) Select the "Fast Track > Plot formants..." button (**red arrow**). This will open up a menu. 

  3) Select whether you want to add to a plot or make a new one (green arrow). 

  4) Determine your desired settings and hit 'Ok' or 'Apply' (**blue arrow**). Apply keeps the menu window open for more plotting.

<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_4.png?raw=true" width = 85%></p>
<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_5.png?raw=true" width = 85%></p>
<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/file_analysis_6.png?raw=true" width = 85%></p>
<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/vowel_tracks.png?raw=true" width = 85%></p>
<p align = "center"><img src = "https://github.com/santiagobarreda/FastTrack/blob/master/docs/vowelplot.png?raw=true" width = 85%></p>


If an entire sound will be analyzed, make sure there are trackable formants across the whole sound. Please see [preparing sounds](Preparing-sounds) for more information. 


To analyze a single sound file:



  3. Adjust setting or leave defaults, and select 'Ok' (or 'Apply' to not lose the form).

&nbsp;

Optionally, Fast Track can return (anything saved will go into your working folder):

  * A formant object containing the formant tracks.
  
  * A table containing formant measurements, predicted formant measurements, formant bandwidths, f0, and intensity measured at each time point. 
  
  * A CSV file containing the same information as the table.

  * A figure will automatically be generated showing either the final analysis or comparing all potential analyses.   

&nbsp;

After the initial analysis, if desired:

5) Select the output formant object and its corresponding sound file. Select the "Fast Track > Edit tracks (sound)..." button.

6) Edit the formant object manually, and save updated formant objects, images or CSV files.

