# Service Management

## Services

check_monservstate 

This is a formating program to report on a pre-created file; I am not sure this works. It requires monitored.services to be placed in a known location, currently to be co-located with the program. 

check_service 

This runs the service program and reports on the result, by status or for a single service.It uses /tmp files which can be delted using the tidy switch

`check_service on|off|all|tidy|help|<service name>`

## service definition files

deluge.service

noip2.service

## Bugs

check_monservstate & monitored.services are fragile wrt to location and poorly named. (They were written for a specific purpose, of cleaning a Raspberry PI build on Jesse. I am not sure they are needed today.)