# WhatsNew

## Description

I tried to write a script that lists those packages installed by me after the initial boot.

The initial design of this program compares the installed packages with a manifest and produces a list of the newly installed packages i.e. those that I have installed. It was amended for some distros to use apt-mark rather then obtain the manifest and the manifest retrieval paths were put into abeyance.

It declares functions, analyses the switches. checks that it has the privileges and resources it requires and then performs its work

It needs an install, verbose, clean, help, purge and show switch

This was meant to work on various distributions, but most importantly Raspbian and Elementary as their distribution upgrade processes were complex and difficult. 

It has a configuration file, a secondary config file. It uses the hard coded location /opt/etc to hold its databases, logs and configuration files. It must run with the -i flag, to install a load of stuff. It needs dfl1955_functions to be available. 

## Version Control

This was heavily amended on 29th March 2019, to use apt-mark, tidied up in August 2019 to make the code easier to grok and further amended on 29th March 2019, to use apt-mark. It was further amended in May 2020 to correct parameter validation code and amend the Raspbian code paths. 
## RFC

This would be fun to write as an interactive prog like ftp

## Bugs

It doesn't work for Raspbian; there is no original state file that I can find.

apt-mark is implemented as a function and only pipes via `tee`, I need a redirection to make it non-verbose

This code was meant to work for Ubuntu and needs to be retested.

`comm -23 <(apt-mark showmanual | sort -u) <(gzip -dc /var/log/installer/initial-status.gz | sed -n 's/^Package: //p' | sort -u)`

but does not work for Raspbian; the initial-status.gz is not there.

This might be useful for Raspbian.

`apt list --installed | grep -v automatic | cut -f1 -d"/" > installed.packages.notautomatic`

but would need to be run the instant after the first boot. This https://github.com/termux/termux-packages/issues/674 also applies and has alternate runes.

I originally sought with Raspbian to obtain a manifest from a remote source and use this as my source for those packages bundled with the install. There is a lot of code around in these programs that was inserted to support this functionality. It needs to be remediated. 


## Additional Files

whatsnew.db is meant to control if the program uses a remote fetch for the manifest or not

/opt/etc/whatsnew.conf holds various parameters mainly resource locations

I found https://linuxhint.com/list-installed-packages-raspberry-pi/ which describes using apt-mark on a raspberry pi.



