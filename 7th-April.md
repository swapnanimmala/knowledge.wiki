
## Assignment:
```
"Write the shell script that 
1) Creates new directory and 
2) Add three files with contents in it
3) Rename all files in the current directory that end in “.txt” to begin 
with today’s date in the following format: YYYY-MM-DD. 
Execute bash file

For example, if i have 3 files in the current directory and
 today is April 08,2022 it would change name from 
“test.txt” to “2022–04–08-test.txt”."
```
## Solution: (base) Deepaks-MBP:swapna dsama$ sh date.sh

``` shell script

#!/bin/bash
rm *.txt
echo "first file" > file1.txt
echo "second file" > file2.txt
echo "third file" > file3.txt
currentdate=$(date +%F)
echo "Today's date is:" $currentdate
for name in *.txt
do
  mv $name $currentdate-$name
  echo "File name prefixed with date:" $currentdate-$name
done



```