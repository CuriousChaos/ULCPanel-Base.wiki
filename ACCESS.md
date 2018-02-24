## ACCESS command 
### Network access at your fingertips.

ACCESS is a tool to allow you to utilize multiple network-based commands.
Not meant to be edited, but you can if you want.

*EXTENSIONS:*

`-p`

Ping utility. Amount of pings to send, and to where.

`-ic`

Opens IFCONFIG.

`-r`

Shows your ROUTE table.

`-nt`

Opens NETSTAT.

`-tr`

Uses TRACEROUTE to specified location.

`-trs`

Uses the simplified TRACEROUTE to specified location.

`-host`

Prints out the HOSTNAME.

`-ifup`

Uses IFUP on specified interface.

*EXAMPLES:*

`access -trs 192.168.1.7`

`access -ifup wlan0`

`access -host`

`access -ic`

`access -p 5 192.168.1.9`