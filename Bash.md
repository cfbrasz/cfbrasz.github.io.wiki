If you're brand new to it, check out a tutorial like [https://www.taniarascia.com/how-to-create-and-use-bash-scripts/](https://www.taniarascia.com/how-to-create-and-use-bash-scripts/).

Anything you run in the command-line can be put into a Bash (or shell) script, and Linux and Macs come with Bash by default. You can use Bash syntax in the command line too. Useful commands and tips are provided below for reference.

## Command history, keyboard shortcuts

First, a few tips that should speed up productivity:

Access previous commands in the terminal with up and down arrows.

Press tab to autocomplete command or file names as you type them. (If nothing comes up, press tab again to see all autocomplete options.)

#### Cursor navigation and deleting

Ctrl-left/Ctrl-right jump one word

Ctrl-a or Home / Ctrl-e or End jump to start/end of line

Note: these can be used in text editors as well. If you want a text editor where you can quickly navigate a document without having to use a mouse, I'd recommend checking out [Vim](https://www.vim.org/) or [Emacs](https://www.gnu.org/software/emacs/). (I use [GVim](https://github.com/cfbrasz/cfbrasz.github.io/wiki/gvim), or graphical Vim, which still allows you to use the mouse.) There is a bit of a learning curve to these, though.

Ctrl-w deletes previous word

Ctrl-u deletes from start of line to cursor

Ctrl-k deletes from cursor to end of the line

#### Copying and pasting

Highlight text with the mouse to copy into primary buffer

Paste with middle mouse button

Ctrl-Shift-c/Ctrl-Shift-v copy and paste into a secondary buffer (this is the same one which is normally Ctrl-c/Ctrl-v)

## Basic commands

ls: list current directories

cd: change directory

mkdir: make directory (use -p to suppress warning if directory already exists)

cp: copy file (or directory with -r (recursive))

rm: remove file (or directory with -r)

echo: print whatever comes after (including variables) out to the terminal

gedit: open a gedit window

eog: (eye of gnome) open an image file

top: display CPU usage

## Variables
Accessed with $ as follows:
```
a=10
echo $a
```
prints 10

## Integer arithmetic
Evaluate expressions involving variables inside $[ ]
```
a=10
b=3
c=$[a/b]
echo $c
# c=3 (integer division takes floor)

d=$[a%b]
echo $d
# d = 10 mod 3 = 1

e=$[a*(b+1)/2]
echo $e
# e = 10*(4)/2 = 20
```

## Floating-point arithmetic
Use `bc`:
```
echo "scale=3; 17/3" | bc
```
returns 5.666. `scale` gives the number of decimal points.

Use variables and save output as variables with something like
```
dx=0.1
n=101
for ((i=0; i < n; i++)); do
  xCur=$(echo "scale=1; $i*$dx" | bc)
  xFmt=$(printf %04.1f $xCur)
done
```
`xFmt` will be 00.0 up through 10.0 with padded zeros.

## Command-line arguments
Say you have a script multiply.sh which contains
```
#!/bin/bash

a=$1
b=$2
echo $[a*b]
```
Running `bash multiply.sh 3 7`
would print 21, because you passed in the arguments 3 and 7 through $1 and $2.

## If statements
To switch between test cases of an experiment to analyze, you can use if statements, which are closed by fi:
```
tc=$1
if [ $tc -eq 0 ]; then
  # Run code for tc=0
elif [ $tc -eq 1 ]; then
  # Run code for tc=1
else
  # Run code for any other case
fi
```

## For loops
To loop through all files of a particular file type (say .jpg) in a directory, use [wildcard expansion/globbing](http://tldp.org/LDP/GNU-Linux-Tools-Summary/html/x11655.htm):
```
for img in *.jpg
do
  echo $img
  # Commands on the image here
done
```

To loop through a specified range (more akin to traditional for loops), use
```
iStart=0
n=10
for ((i=iStart; i < n ; i++))
do
  echo $i
done
```

You can also use something like
```
for i in {0..10..2}
do
  echo $i
done
```
to get `0 2 4 6 8 10`, but variables don't work inside the braces.

## Stripping prefixes (including leading-edge 0s) and suffixes from strings
Often it is useful to extract a number associated with an image from a movie. Say you have a folder with the images "bubble_burst_0001.jpg" through "bubble_burst_0200.jpg", and maybe you want to shift the numbers so image number 13 becomes number 1 because that's when the bubble bursts. You could do this (and crop or whatever else) with
```
offsetNumber=12 # image bubble_burst_0013.jpg will become 0001.jpg
mkdir -p modified # folder for modified image numbers
for img in *.jpg
do
  # Strip prefix with %
  imgNumber=${img%*burst_}
  
  # Strip suffix with #
  imgNumber=${imgNumber#.jpg}

  # Strip any leading 0s using sed (otherwise arithmetic won't work right)
  imgNumberBare=`echo $imgNumber | sed 's/^0*//'`

  newNumber=$[imgNumber-12]
  
  # Format to put leading 0s back in so that ffmpeg can make movies
  newNumberFmt=`printf %04d $newNumber`

  cp $img modified/$newNumberFmt.jpg
done
```

This script uses a few commands worth introducing separately:

## Formatting numbers
`printf %04d $newNumber`
prints newNumber as a 4 digit integer (with leading zeroes if necessary to make it 4 digits long).
```
pi=3.14159
printf "%.3f\n" $pi
```
prints 3.142 and adds a newline character (echo automatically adds this).

## Saving the output of a command to a variable with `` or $()
```
newNumberFmt=`printf %04d $newNumber`
newNumberFmt=$(printf %04d $newNumber)
```
The command between the backticks `` or $() is replaced by the output of that command, so you can save them to variables.

## Piping and redirection
The output of one command is entered as input to another.
  `ls -l | more`
Lists the current files and directories in long format and passes that to more, which allows you to scroll through them by pressing space. Equivalent to
``` 
ls -l > temp.txt
more temp.txt
rm temp.txt
```
Here we've used the redirection operator > to save the standard output (what the terminal window displays after running `ls -l`) to a new file, temp.txt.

## Replacing strings with sed
We also used sed in the above example, which allows you to modify streams (strings or text files).

`sed -i 's/old-text/new-text/g' input.txt` replaces all instances of "old-text" with "new-text" in input.txt. (Without the last g, only the first instance is replaced.)

From the example,
  `echo $imgNumber | sed 's/^0*//'`
passes a string containing the variable $imgNumber, and sed replaces all 0's (arbitrary number signified by *) at the beginning of the line (location signified by the ^) with the empty string, removing leading 0's.

I also sometimes use sed to save the arguments I called for a script I used to initialize a simulation. Something like
  `sed -i '7s/.*/# bash setupSims.sh '$1' '$2' '$3' '$4' '$5' '$6' '$7'/' $outdir/setupSims.sh`

That replaces the entire line 7 of `$outdir/setupSims.sh` with `# bash setupSims.sh '$1' '$2' '$3' '$4' '$5' '$6' '$7'/'`, where the command line arguments will be replaced by the arguments used when running the script. By copying the script to this outdir and storing the commands in line 7, I can reproduce exactly how the simulation was setup in case I change the script later.

## Fixing csv's saved with excel
Excel adds commas to the end of every row in when saving in csv format, which can give Python importing scripts trouble (np.loadtxt in particular). Fix these files with the command
```
sed -i 's/,.$//' test.csv
```
`$` indicates the end of the line, and the `.` is there for a final end of line character that is in the file after the comma. (Without it nothing is removed.)

## Processing csv's with awk
`awk` is a command-line utility made for manipulating text files.
`awk '{print $1}' fileName.csv` will print the first field from each line (ie the left-most column), using the default field-separator, space.

For csv files, we need to specify the field separator as a comma, which we can do with `awk -F ',' '{print $2}' fileName.csv`.

If we want to clean up a file by removing all rows where the third entry is `---`, we can do so with the command
```
awk -F ',' '$3 != "---"' file_original.csv > file_cleaned.csv
```
awk prints the whole line by default, though you can restrict the output to fewer columns by using the printing syntax:
```
awk -F ',' '$3 != "---" {print $2 "," $3}' file_original.csv > file_cleaned.csv
```
Note: this worked for the smaller raw data file I checked, but not one where I manually concatenated the files together in Excel, because there was an end-of-line character as part of `$3`. A better way to do this is to use the regular expressions in awk as follows:
```
awk -F ',' '$3 !~ /---/' file_original.csv > file_cleaned.csv
```
will only print lines that don't match `---`. The `!` negates the matching, and see [https://opensource.com/article/19/11/how-regular-expressions-awk](https://opensource.com/article/19/11/how-regular-expressions-awk) for more on regular expressions.

Useful looking link: [https://catonmat.net/awk-one-liners-explained-part-two](https://catonmat.net/awk-one-liners-explained-part-two)

## Unzipping tar.gz files
```
tar -xvzf community_images.tar.gz -C my_images
```
See [https://askubuntu.com/questions/25347/what-command-do-i-need-to-unzip-extract-a-tar-gz-file](https://askubuntu.com/questions/25347/what-command-do-i-need-to-unzip-extract-a-tar-gz-file)