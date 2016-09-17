# Some more details

The Gateway offers 2 differents services  
Service "route" that route from a specific udp port (udpListenPort) to the serial link and from the serial link to a specific udp port (routePort)  
Service "trace" that route  from the serial link to a specific udp port (tracePort) mainly used for debuging  
Those 3 consecutive bytes "0x7f7f7f & 0x7f7e7f" are not allowed to be sent  
So if you need to send raw data (not ASCCI) you must separate each 2 bytes with a ASCII or 0x00 byte  

    4 GPIO are used in output mode (3 LED 1 signal)
    2 GPIO are used in input mode (1 for set in debug mode, 1 for set in configuration mode)
 