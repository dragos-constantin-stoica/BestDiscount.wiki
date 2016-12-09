# The hardware configuration
This prototype is based on:
- Pipsta thermal printer
 - [Home page](http://www.pipsta.co.uk/) 
 - [Code samples in Python](https://bitbucket.org/ablesystems/pipsta/overview) 
 - look at: Documentation, QRCode sample, Banner sample 
- NanoPi 2 
 - [Home page](http://www.nanopi.org/) 
 - [Wiki](http://wiki.friendlyarm.com/wiki/index.php/NanoPi_2) 
 - [Support](http://www.friendlyarm.com/)

The printer is connected via USB port to NanoPi 2. The printer has a separate power supply. NanoPi 2 runs Debian distribution from Frinedlyarm with Python libraries required by Pipsta printer and CouchDB v1.6 installed from sources.

NanoPi 2 acts as AP:
```
SSID: nanopi2-wifiap
Open connection
IP: 192.168.8.1
```
The users must connect to this AP before using the thermal printer. The user may connect via smart phones, tablets or any device with WiFi and an application capable to issue a GET request.
CouchDB is accessible via http://192.168.8.1:5984/_utils or http://127.0.0.1:5984/_utils/fauxton/index.html