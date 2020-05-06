Often linguists have long recordings and want to analyze subsections of this. If the subsections are indicated in textgrid files, there is a function in Fast Track that can help you get the files ready for use in Fast Track by cutting them with the appropriate padding.

&nbsp; 

If you select a sound and its corresponding textgrid, you will see a new option: "Fast Track > Chop up sound file". If you select this you will see a form appear. Indicate:

  * _Folder_: Cut sounds will be placed in this folder. 

  * _Segment tier_: Which tier has segmental information

  * _Word tier_: Which tier has word information.

  * _Marker_: Only segments with this mark at the end of them are extracted. By default this is "_x".

&nbsp; 

The function goes through the textgrid and extract all sounds with "_x" at the end of the segment label. The reason for this is that often we are interested in only a small subset of sounds and analyzing all vowels is time consuming, and then leads a researcher to have to pick through the analyzed data to find what they are interested in. Of course, this function can be modified in any way to suit individual needs, and will likely be refined in the future. For example, right now it only works if you have a word tier, although this is not strictly necessary for the primary purpose of the function.

&nbsp; 

#### Output
_____

The function outputs the cut sound files, one file for each indicated segmental interval. The naming convention for the files is 'filename_XXXX' where filename corresponds to the original large-sound filename, and XXXX corresponds to the number of the file (1st = 0001, 2nd = 0002, etc.)

the function also generates a CSV file containing the following information across columns, with one row for each file:

  * file
  
  *  filename	
  
  *  vowel	
  
  *  interval	
  
  *  start	

  *  end	

  *  word	

  *  word_interval	

  *  word_start	

  *  word_end	

  *  previous_sound	

  *  next_sound	

  *  previous_word	

  *  next_word

 
