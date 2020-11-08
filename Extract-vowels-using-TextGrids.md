*[To access the tools, select 'Fast Track > Tools' in Praat.]*

This is out of date! I will update soon, but the instructions on the function form are accurate. 

</br>

This function will automatically extract vowels from a larger sound file based on information in TextGrids. It can do this for one file or for an entire folder of files at once. To use this, go to "Fast Track > Tools" in Praat, and then select the option to "Extract vowels with TextGrids. The following menu will pop up. 

### Before closing the options menu (this is important)


When the options form is generated a Strings object called "vowels" will be placed into your Praat objects window. This object contains all of the vowels in the commonly-used ARPAbet symbol set (AA AE AH AO AW AX AY EH ER EY IH IX IY OW OY UH UW UX). All segments with labels included in this Strings object will be extracted from the sound. If you only want a subset of vowels, leave only those in the String object before running the function. If you want to extract segments with other labels, add these to the Strings object. 
<br>      
     
### Options Menu
![](https://github.com/santiagobarreda/FastTrack/blob/master/docs/extractvowels.png?raw=true)

### Options
#### Folder Options

  * **Sound folder**: The path to a folder containing wav files. 

  * **TextGrid folder**: The path to a folder containing TextGrid files. Only wav files with corresponding TextGrid files will be processed. 

  * **Folder**: this is the output folder for all vowel files and CSV files. 

All three folders can be the same, or users can use three separate folders for the sake of organization.  
  
#### Tier Options

  * **Segment tier**: Which tier has segmental information? This is mandatory.

  * **Word tier**: Which tier has word information? This is optional and ignored if equal to 0.

  * **Segment tier**: Do you want to collect comments from some specific tier? This is optional and ignored if equal to 0.


#### Collection Options

  * **Select stress**: Collection of vowels can be limited to those with primary or secondary stress. 

  * **Words to skip**: Vowels from any words entered here will be skipped (must be an *exact* match). This let's 'frame' words be skipped (e.g., 'the', 'please say').

  * **Buffer**: Vowels can be 'padded' with an extra bit of sound to allow for analysis right up to the edge of segmental boundaries. Please see [preparing sounds](https://github.com/santiagobarreda/FastTrack/wiki/Preparing-sounds) for more information. If you set this to 0, you will lose the 25 ms on either edge of the segment. 


### Outputs

The outputs are:

  * Sound files: wav files named *filename_N*, where N is a four digit number (i.e., 0001, 0002) associated with each vowel. Vowels are numbered sequentially from start to finish and skipped vowels are not numbered. Numbers begin at 0000 for each file.

  * CSV files: Named *filename_segmentation_info.csv*. These contain information about the context of the extracted sounds, vowel durations, stress, comments, and more. 

![](https://github.com/santiagobarreda/FastTrack/blob/master/docs/segmentationcsv.png?raw=true)



