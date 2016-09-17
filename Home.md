# Welcome to the Esp8266IPSerialGateway wiki!

 ## This code runs on ESP8266 chip  
  

    It makes ESP8266 acting as Serial / UDP gateway  
    * It allows to route up to 30 bytes  
    * It transfers any 2 consecutive bytes binary data  


  
   ** There no need to modify the code to fit your need**  
    Configuration has to be done with a FTI (serial/USB) connection (3.3volts) (38400 b/s both NL&CR)  
    Parameters are stored inside Eeprom  
    It listens on specific udp port (udpListenPort) and can receive Udp data from any IP server
    It sends date to one specific IP address  

You can find how to do the hardware here: [http://www.instructables.com/id/How-to-Make-Your-Own-WIFI-Gateway-to-Connect-Your-/](http://www.instructables.com/id/How-to-Make-Your-Own-WIFI-Gateway-to-Connect-Your-/)