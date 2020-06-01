# whatsmyip
## description

This obtains the ip address of a given ethernet device, via menu or from the cli, it echoes it to stdout via a file.

There is an optional switch, -h help, -m menu, -d a debug mode enhanced diagnostics  or -b which allows the naming of the device on the command line. i.e. using -m offers you a list of devices from which you can choose or -b allows the specification of the device from which the ip address is to be taken.

`whatsmyip -m | whatsmyip -b wlo1`

It uses ifconfig to retrieve the ip addess.

This needs to run as root mainly because it writes the address to a file. 

## Bugs
It needs to run as root, this should be remediated or tested for.

The debug code, designed to make more displays is a bit iffy.
## Enhancements
It could do with an install switch (or test) to install the persistance file and ensure permissions were broader than they are today. 

It could do with a clean to delete the persistance file, and possibly a switch to merely 'cat' the file.

Why not use ip -4 or my showsysip script
## Version Control
This was fixed for elementary 5.0 on 30th May 2020. The commented version is marked as 1.2
## Additional Files
It uses /usr/local/etc as its persitance store location