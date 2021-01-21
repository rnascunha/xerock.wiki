#### Keep alive

Keep alive is a set of timers that will check if the TCP connection is still valid. The parameters are:

Parameters|Description
----------|-----------
Idle|the interval between the last data packet sent and the first keepalive probe
Interval|the interval between subsequential keepalive probes, regardless of what the connection has exchanged in the meantime
Count|the number of unacknowledged probes to send before considering the connection dead and notifying the application layer

At Windows, there are some limitations depending on implementation or Windows version. You can force the use of one implementation using the `-DCONFIG_KEEPALIVE_OLD=<0|1>`: 

* `1` (old): at this implemention, the *Count* parameter will be ignored. This parameter is fixed based on the Windows version. [link](https://docs.microsoft.com/en-us/windows/win32/winsock/so-keepalive); 

* `0` (new): here the parameter *Count* is only considered starting Windows 10 version 1703. 
[link](https://docs.microsoft.com/en-us/windows/win32/winsock/ipproto-tcp-socket-options);

[More about keepalive](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/overview.html).