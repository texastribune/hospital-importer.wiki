Hospital Data Update - Oct. 21, 2015
====================================


+ Downloaded the list of Texas hospitals from Medicare.gov, [Hospital General Information](https://data.medicare.gov/Hospital-Compare/Hospital-General-Information/xubh-q36u) - filtered by State: TX.
+ Created a virtualenv & installed csvkit.
+ Join old hospital data w/ new hospital list to find new hospitals, and which old hospitals are no longer on the list. `csvjoin -c 1,1 --outer Hospital_Data_Merge_TX.csv Hospital_General_Information.csv > Hospital_Merge_102115.csv`


