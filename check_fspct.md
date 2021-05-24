This is designed to allow an alert to be raised if a file system threatens to burst.

It uses _showfspct_ and _notify-send_, so both need to be in a path. 

It is hard coded to / and 95%.

On my systems it needs to be installed via _cron_, it needs a hysteresis control and probably needs a call to _logger_ and a means of notifying my phone.

I say more at [Event Monitoring](https://davelevy.info/wiki/event-monitoring/) & [Raspberry Pi & Messages](https://davelevy.info/wiki/raspberry-pi-and-messages/) on my wiki.

I probably need an Event Monitoring page at which this becomes a sub page. 