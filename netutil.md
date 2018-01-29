### How to configure
There are three monitoring implementations, They are based on ping (ICMP), TCP/IP,Tracert.Default configuration file located at config/config.properties.

***
Global properties

***

* reporting.url
 is an external endpoint which needs send the error report
> `reporting.url=http://localhost:8181/errorrport`
 * hosts which need to monitor
> `hosts=google.com,4.2.2.64`

***

ICMP protocol-specific properties.
Describes specific configuration ,used in the ICMP Ping service
***
 
* icmp.enable it can be enable /desable by specifying the icmp.enable . values are true /false
> `icmp.enable=true`

* icmp.command can be configured.Default is set specific to Linux
> `icmp.command=ping -c 5 HOST'

* icmp.delay define scheduled period between two ICMP ping for a given host.Delay define a number of milliseconds.Default is 5S
> `icmp.delay=5000'


***
TCP/IP protocol  specific properties. Describes specific configuration ,used in the TCP/IP Ping service
***


#tcpip.enable - tcpip service can enable by setting the property into true 
tcpip.enable=true


#tcpip.delay - number of miliseconds between two consecotive ping jobs
#Default is 5s
tcpip.delay=5000


#tcpip.request.timeout  - number of miliseconds waits until a response
#default is 1s
tcpip.request.timeout=1000



***
TRACE Route specific properties.
Describes specific configuration, used in the traceroute 
***

* traceroute.enable - service can enable by setting the property to true
`traceroute.enable=true`

* tracert.delay - a number of milliseconds between two consecutive trace  jobs
`tracert.delay=5000`

* tracert.command - trace route command .Default value set sepecifc to the linux env
`tracert.command=traceroute HOST `




### How to run
the following command start the service with default settings.
` java  -jar target/net-util-0.0.1-SNAPSHOT.jar`
