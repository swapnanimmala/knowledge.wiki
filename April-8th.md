## Assignment

```
    1. Shell script to check if directory exists create one if doesn't exist, 
    2. change to the directory if exists 
    3. pass an argument for no of files to be created and create those many files with the naming sequence as below with text as 
    'DevOps is fun, I love machines, and I'm liking Linux. Linux is an open-source OS'. 
    4. Now replace text from Linux to DevOps and 
    5. print no of word count matched with DevOps against each file. 
    6. Finally delete all files inside the directory

    Input : 3 or 4 or 5

    FileName Ex: linux1.txt, linux2.txt, etc based on input

    Output: 
        linux1 3 ( no extension)
        linux2 3  etc

    Hint:
    case-insensitive search and replace"
```   

## Solution: (base) Deepaks-MBP:practice dsama$ sh exercise2.sh -d swapna1 -n 3

```shell script 
#!bin/bash
while getopts 'd:n:' flag;
do
    case "${flag}" in
        d) dir="${OPTARG}" ;;
        n) num="${OPTARG}" ;;
        *) exit;;
    esac
done
echo "Directory to be created: $dir"
echo "Number of text files in it should be $num"

if [ -d "$dir" ];
then
    echo "Directory $dir exists so creating files in that directory"
else
    echo "Directory $dir doesn't exist.Creating a new one with that name and creating files in it"
    mkdir $dir
fi
cd $dir

for seqnum in $(seq $num)
do
    echo "DevOps is fun, I love machines and I'm liking linux. Linux is an open-source OS" > linux$seqnum.txt
done

echo "Created $num files with text in that directory as below:"
for file in $(ls linux*.txt)
do
    echo $file: $(cat $file)
done
echo "Replacing the word linux with DevOps in all the files:"
sleep 2
for file in $(ls linux*.txt)
do
    sed  's/linux/DevOps/ig' $file > temp.txt
    echo $file: $(cat temp.txt)
    mv -f temp.txt $file
done
echo "Removed the file extensions and displaying the 'Devops' word count for each file:"
for file in $(ls linux*.txt)
do
    count=$(grep -o  'DevOps' $file | wc -l)
    echo $(echo $file | cut -f1 -d '.') $count
done
echo "Now deleting all the files in $dir directory..."
for file in $(ls linux*.txt)
do
    rm $file
done
cd ..
sleep 2
echo "List of files in "$dir" after deleting is :
$(ls -a $dir)"

```