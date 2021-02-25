After a completed folder analysis the working directory will contain the following folders:

  * csvs
  * formants
  * formants_edited
  * formants_winners
  * images_comparison
  * images_winners
  * infos
  * processed_data
  * regression_infos
  * sounds

The folders contain information related to the stage of analysis when they are created. Folders are organized below in this order. 

## Track formants

### formants
The *formants* folder contains the Praat formant analysis objects saves as plain text files. The naming convention is 'filename_N_.Formant' where 'filename' is the name of the wav file being analyzed. The N in the file name correspond to the analysis step, and the extra '_' after the 'N' is just to make my life easier. This folder will contain (total number of files) x (total analysis steps) files so you hay have a lot, but they will usually be tiny (<50 KB).

### infos

The *info* folder contain the log files detailing the analysis carried out for each file. The folder and log files are created not but are updated as the analysis proceeds. The structure of the [log files is explained here](Log-Files) 

