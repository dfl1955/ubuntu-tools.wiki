# Space Monitoring

I have implemented a simple space monitoring system which focuses on file descriptors but also measures gross size. 

## Functionality and usage

spacecheck uses _du _to discover how much space is used and writes it into a history file and a current state file. The history file contains the amount of space used and a timestamp, and the history file is managed using logrotate.

countfiles uses _find _to count the number of files. It has switches, a -b for batch mode.

filecheck uses countfiles to count the number of files in use and writes a current state and history log. The history file contains the number of file descriptors used and a timestamp, and the history file is managed using logrotate.

filealarm tests the recorded number of file descriptors and invoke the trigger program if the number of FD’s is above a certain threshold. The threshold is a parameter to the program. This program uses a lock file.

filealarm.help holds the help text for filealarm.

Spacecheck, filecheck and filealarm are all run by cron. 

## Known Errors 

This programme has been written for davelevy.info, a system for which I do not have root privilege. It's log and data file locations are held as variables within the scripts. It would benefit from holding these locations in a common /etc file. 

The remediation trigger is also held as a variable and in fact should be considered to be tightly coupled. The system would benefit from having an error code/remediation program map.

The history files need to be passed through a plotter. 
