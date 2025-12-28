# APT Tools
I wrote four scripts to manage the APT cache. I have collected them in [APT Tools folder](https://github.com/dfl1955/ubuntu-tools/tree/master/apttools)

1. run_aptjob to run the apt update/upgrade which logs itself in a private log
2. run_updatedb to run updatedb which logs itself in a private log
3. check_aptrepo which checks the repo and reports to the screen via zenity or notify-send if a download is required. 
4. when_lastaptjob + fileage.py? which examines the apt job logs and reports how old the last record is. 

runaptjob has the following flags:

        -i	creates the default working directories
	-c	checks the logdir
	-d	the dpkg command if the last apt failed
	-h	prints this message
	-u	runs upgrade, default is update only
	-x	destroys the logdir and its contents

The -i flag may require the prior existence of /opt/local. It also requires locate and logrotate