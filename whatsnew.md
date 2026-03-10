# WhatsNew

## Meta

Ver 1.9 is installed on Raspian 2025, Ver 1.8 is installed on Ubuntu 24 & hosted here 22/9/2025

## Description

I tried to write a script that lists those packages installed by me after the initial boot. This would help me rebuild the image  if needed. This was meant to work on various distributions, but most importantly Raspbian and Elementary as their distribution upgrade processes were complex, difficult and destructive.

The initial design of this program compares the installed packages with a manifest and produces a list of the newly installed packages i.e. those that I have installed. It was amended for some distros to use apt-mark rather then obtain the manifest from the repo and the manifest retrieval code paths were put into abeyance. At v1.8, the Debian distro code paths used dpkg --list to determine the initial and current states. 

It declares functions, analyses the switches. checks that it has the privileges, including super-user priviliges and resources it requires and then performs its work. It has an install, verbose, first-time, clean, help, purge and show switch.

It has a configuration file, a secondary config file. It uses the hard coded location `/opt/etc` to hold its databases, logs and configuration files. It must run with the -i flag, to install these resources. It needs dfl1955_functions to be available. It will make a manifest file using the -f switch

## Version Control

This was heavily amended on 29th March 2019, to use apt-mark, tidied up in August 2019 to make the code easier to grok and further amended on 29th March 2019, to use apt-mark. Prior to this it was conceived there would be a helper programme called whatsnew.getmanifest which would fetch the install list from the distribution repo. (This has virtually gone.) It was further amended in May 2020 to correct parameter validation code and amend the Raspbian code paths.  It was amended again in Dec 2022 to improve the Raspbian code paths. The current and initial manifests are constructed using dpkg for Raspbian. The initial manifest must be run as soon as possible after the OS Installation.

## Arguments

There are flags to run in install, verbose, clean, help and show modes. Using no switches causes the program to refresh current state manifest and display the afterthoughs file, contains a list of packages currently installed but not installed in the original manifest. 

-i there is an install leg,  it checks the file systems structures, and creates the configuration file which specifies the working folder and other parameters, it creates a key value database to match release names with Linux classes. 

-m was meant to be a manifest retrieval. This may be superseded as dpkg and/or the manifest is installed from data held within the OS image. These code paths have been removed.

-v sets the verbose switch, the code to make this do something  has not been implemented; this option will also cause the  afterthoughts file to be refreshed and displayed. i.e. execute the main process paths

-f creates the install catalog, the code paths are OS dependent. 

-c removes the three data files from the working directory

-p removes the working directory and the .conf file.

-s lists out the most recent afterthoughts file, i.e. all  packages installed after the manifest copy was created.

An error switch causes the usage message to be displayed e.g. -?|-h

## RFC

This would be fun to write as an interactive prog like ftp

## Bugs

For the -f code path, the Ubuntu and Raspbian legs have not been tested. Rasbian for Desktop has been tested and is referred to as Debian. The final push to the working directory HAS NOT been implemented. Running on Raspian on ARM requires testing. This code was meant to work for Ubuntu and needs to be retested.

apt-mark is implemented as a function and only pipes via `tee`, I need a redirection to make it non-verbose or merely drop the function.

This is the recommended Ubuntu code.

`comm -23 <(apt-mark showmanual | sort -u) <(gzip -dc /var/log/installer/initial-status.gz | sed -n 's/^Package: //p' | sort -u)`

but does not work for Raspbian; the initial-status.gz is not there. This might be useful for Raspbian.

`(apt list --installed | grep -v automatic | cut -f1 -d"/" > installed.packages.notautomatic) || (dpkg --list | egrep "^ii"  | cut -f3 -d" " | sort -u  > ${WORKDIR}/manifest.bydpkg)`

but would need to be run the instant after the first boot. This https://github.com/termux/termux-packages/issues/674 also applies and has alternate runes.

I originally sought with Raspbian to obtain a manifest from a remote source and use this as my source for those packages bundled with the install. There is a lot of code around in these programs that was inserted to support this functionality. It needs to be removed. 

On raspbian, I had problems with comm, and wrote tcomm.tcl to do the work. 

This is a mess and needs to be tidied up. 

## Additional Files

whatsnew.db is meant to control if the program uses a remote fetch for the manifest or not

/opt/etc/whatsnew.conf holds various parameters mainly resource locations

I found [list installed packages raspberry pi](https://linuxhint.com/list-installed-packages-raspberry-pi/) which describes using apt-mark on a raspberry pi.

## See also 

https://thelinuxcode.com/list-installed-packages-raspberry-pi/

https://www.cyberciti.biz/faq/apt-get-list-packages-are-installed-on-ubuntu-linux/

https://askubuntu.com/questions/17012/is-it-possible-to-get-a-list-of-most-recently-installed-packages

[man comm](https://linux.die.net/man/1/comm)

[Raspian & APT](https://davelevy.info/wiki/raspian-apt/) on my wiki, not so useful as it was not extended to cover this functionality.

I also ran a google gemini query, "On debian linux, are there commands or packages that list those programs installed after the intial installation, and how does one list those packages that have been installed since 1st install?"
