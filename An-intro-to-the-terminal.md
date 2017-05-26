# Terminals

This guide is to explain how to use terminals and to give you a basic overview of how terminals work. A terminal simply a basic command line interpreter which allows you to issue simple commands to the machine and string longer sets of commands together. UNIX operating systems utilize all have a terminal present called the **Unix shell** and the unix shell speaks multiple languages but it's main one we are discussing is Bash.  The Unix shell is so ubiquitously used that it has even been introduced  to windows 10. 

## Basic Bash commands

* `-F` lists working directories and files / unsure what -f does, but its similar, lists everything
* “ls” – lists whats avaibale in the current directory
* “cd” - changes the directory
* “pwd” -prints workrking directory
* “cd..” - takes you back down a directory
* “tab” - auto complete
* “cd ~ “ -takes you back to your home directory. a tilde character (`~``) works because Unix uses the tilde character as a short-hand way of specifying a home directory.
* “cd -” - chsanges to previous directory
* “cd~/directory/seconddirectory” - tells you where you want to run shell stuff 
* “cd/” - takes you back to the root of all life as you know it
* “cd.” . = directory where I am so its like saying change directory to where I am
* “mkdir” make directory command don't put spaces between folder names, use underscores or you have to do some bull shit fuckery with slashes
* “rm” rm – draft.txt BE CAREFUL it removes directorys rm ~ would delete EVERYTHING 
* rm –r is recursive delete
* cp is a copy command
* Mv is the move rename and move commad
* ALSO display file path to picture lets you view images form the terminal
* * is a useful wild card
* wc is a word count command
* wc *.pdb word counts all files that have a .pdb file
* relative vs absolute paths using the tilda (~) to make it an absolute whereever you are it will go to that area
* "touch" allows the generation of a empty file. i.e ubuntu@:~/workspace/Learning_unix$ touch test.txt

* Echo is useful to echo text which by itself isnt helpful but you can redirect the tect using the '>' character to put files into a txt file i.e  ubuntu@:~/workspace/Learning_unix$ echo "Call me Ishmael." > opening_lines.txt

* less allows us tosee the opening lines of a text document.

* cat The cat command also ddisplays the content of files directly in the command line. ou can use cat to quickly combine multiple files or, if you wanted to, make a copy of an existing file: cat opening_lines.txt > file_copy.txt

* > vs >> . Notice that we use >> and not just >. This operator will append to a file. If we only used >, we would end up overwriting the file. 

* Nano is a basic terminal text edit you could open by typing: nano example_text_file.txt.  to use ithe commands at the bottom this symbol '^' means control so control+ a letter

*grep allows for the searchoing of files to find lines that match a certain pattern. It has a lot of modifiers that you ass after the grep i.e: grep -i opening_lines.txt

                * (-i) ignores case while matching


*  | <- this is the piping command which allows you to pipe one unix commands output to another so you could use grep to search for a file and the the wc command to word count it in one line of code.  **Whenever making a long pipe, test each step as you build it!**  also  **ensure you do your commands to the sever that Dini and Sam administer as a piped command otherwsie you'll pss him off!**

*top and htop resource analysis 

# Reccomended modules for learning Uix shell

## The Unix bootcamp
### This is a direct model off the Griffith lab github but simplified and expanded for understanding 

Found here: [Griffith lab Unix bootcamp tutorial](https://github.com/griffithlab/rnaseq_tutorial/wiki/Unix-Bootcamp)

## Learning shell
### This is an interactive website that builds off the griffith lab tutorial above and teaches you to use shell and write shell programmes

Foudn here: http://www.learnshell.org/
