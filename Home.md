Welcome to the Esp8266IPSerialGateway wiki!

 This code runs on ESP8266 chip
    It makes ESP8266 acting as Serial / UDP gateway
    It allows to route up to 30 bytes
    Is transfers any 2 consecutive bytes binary data
    Only those 3 consecutive bytes "0x7f7f7f & 0x7f7e7f" are forbiden
    There no need to modify the code to fit your need
    Configuration has to be done with a FTI (serial/USB) connection (3.3volts) (19200 b/s both NL&CR)
    Paramters are stored inside eeprom
    2 default services are defined
    It listens on specific udp port (udpListenPort) and can receive Udp data from any IP server
    By default it sends date to one specific IP address
    service "route" that route from a specific udp port (udpListenPort) to the serial link and from the serial link to a specific udp port (routePort)
    service "trace" that route  from the serial link to a specific udp port (tracePort) mainly used for debuging
    4 GPIO are used in output mode (3 LED 1 signal)
    2 GPIO are used in input mode (1 for set in debug mode, 1 for set in configuration mode) - take care to the 3.3v limitation !!

You can find how to do the harware here: [http://www.instructables.com/id/How-to-Make-Your-Own-WIFI-Gateway-to-Connect-Your-/](http://www.instructables.com/id/How-to-Make-Your-Own-WIFI-Gateway-to-Connect-Your-/)