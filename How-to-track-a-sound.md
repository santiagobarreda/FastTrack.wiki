This process will track a single sound file. _**The file should be cut so that it contains only sections meant to be tracked**_. The reason for this is that the algorithm will look for smoothness across the whole track, and so sections without formants will cause unpredictable errors. Praat uses 50 ms analysis windows so leave 25 ms on either side of the intervals that you wish to analyze when you cut audio files. If default settings are used, the process will be as follows:

1) Select sound object in Praat.

2) Select "Fast Track > Track Sound..." button.

3) Adjust setting or leave defaults, and run script.

4) Functions return a formant object and (optionally), tables, pictures, or CSV files (anything saved will go into your working folder).

If desired:

5) Select the formant object and the sound file, and select the "Fast Track > Finalize tracks (file)..." button.

6) Edit the formant object manually, and save updated formant objects, images or CSV files.

