The KEL103 is an electronic load. The KEL103 supports both Ethernet and USB interfaces. Currently only the Ethernet interface is available in this repository. One downside to the KEL103 is that it uses UDP communication. This makes it a little lest robust and prevents us from using the python SCPI library (however I am sure that UDP communication could be added).

_When setting up the device for the first time you will need to use the USB interface and the Korad GUI in order to put the device into DHCP or static mode_

#### Device Setup
In order to setup the device we need to define our local IP, our devices IP and the port that it is communicating on. The locale IP is the IP of the interface that the KEL103 is connected to. This can be found using ifconfig/ipconfig 
```python
# setup the device
kel = kel103("192.168.8.126", "192.168.8.128", 18190)
kel.checkDevice()
```

#### Device Output Setting
The output of the device can easily be set to on or off. Be aware that if you set this on right away it will assume the device default configuration. If you are testing small devices this could damage your device. Be sure to set parameters before enabling the output
```python
kel.setOutput(False)  
```

#### Changing Device Settings
Once the output is off we can change the devices settings. In this case we are changing the devices constant current load characteristics. Once we have set this we can then enabled our output. 
```python
kel.setCurrent(2.0) #Amps
```
 