Hospital Data Update - Oct. 21, 2015
====================================


+ Downloaded the list of Texas hospitals from Medicare.gov, [Hospital General Information](https://data.medicare.gov/Hospital-Compare/Hospital-General-Information/xubh-q36u) - filtered by State: TX.
+ Created a virtualenv & installed csvkit.
+ Join old hospital data w/ new hospital list to find new hospitals, and which old hospitals are no longer on the list. `csvjoin -c 1,1 --outer Hospital_Data_Merge_TX.csv Hospital_General_Information.csv > Hospital_Merge_102115.csv`
+ Create folder data/10-21-15
+ Copyedit new hospitals and merge into a single list in Excel, rename Hospital_Data_Merge_TX.csv & save in data/10-21-15.
+ Add copy of `hospitals-2014.json` to data/10-21-15
+ Go back to Medicare.gov & download the files listed in `manifest.json` 
+ Update `manifest.json` with new file names.
+ Update `import.py` to set new variable, instead of `old_url` change to `old_url_2013`