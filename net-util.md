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

***

### How to run
the following command start the service with default settings.
` java  -jar target/net-util-0.0.1-SNAPSHOT.jar`
