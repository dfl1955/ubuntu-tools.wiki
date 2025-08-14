# ./purgeandtidy.sh

## Meta

This was drafted by ChatGPT and is designed to delete all files at or below a target start point over two years old and then delete any empty folders.

It was designed to meet GDPR data storage principle and run on a windows 11 system. I use **powershell$ _bash_** to run it. 

It documents the means of defining a sharepoint mount, which I found by using file explorer. You will need to change it; it is hard coded. 

## Arguments

If you run it without arguments, it prints the list of what it will delete. Any argument in $1 will lead to the program deleting its targets.

## Known Errors

It could be a lot cleverer.