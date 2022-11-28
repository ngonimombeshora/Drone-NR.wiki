The following 5G pi-hat was used: 5G pi-hat [SIM8200EA-M2 5G HAT](https://www.waveshare.com/wiki/SIM8200EA-M2_5G_HAT) for the Raspberry Pi.
For this project the Raspberry Pi 3B+ was used.

It is recommended to use the more convenient [RNDIS dial](https://www.waveshare.net/wiki/SIM820X_RNDIS%E6%8B%A8%E5%8F%B7%E4%B8%8A%E7%BD%91)
    You can burn the latest [Raspberry Pi Raspbian system](), reconfigure NDIS dial-up. This as opposed to using Minicom in the terminal for AT commands.

### Connection

Connection of the hat to the pi is done via usb. 
*Expect to see the following devices in ```ls/dev ```

![image](https://user-images.githubusercontent.com/48092966/204292702-5c3c68a8-7114-44f9-8399-ca060b5f4ce6.png)


### Installation

```
wget https://www.waveshare.net/w/upload/1/1e/SIM820X_RNDIS.zip
sudo apt-get install python3-pip
sudo pip3 install pyserial
sudo apt-get install unzip
unzip SIM820X_RNDIS.zip
sudo chmod 777 -R SIM820X_RNDIS.py
```
**To run:**

```
sudo python3 SIM820X_RNDIS.py
```


### Running
AT commands are used to access the pi-hat via terminal using AT commands.
A generic python script has been configured for this. (SIM820X_RNDIS.py)

Some useful commands are:


* *Check the firmware version information:``` AT+SIMCOMATI ``` 
* *Check if the sim card is in good contact: ``` AT+CPIN? ```
* *Turn the radio on (turn off airplane mode): ``` AT+CFUN=1 ```
* *Check that the network mode is set to auto-seek: ``` AT+CNMP=2 ```
* *Check the signal quality of the current environment:```  AT+CSQ ```
* *Check if the registration to the network is successful: ``` AT+CGREG? ```
* *Check internet connection: ``` AT+CPSI? ```
* *Check if the APN corresponds to the operator of the SIM card: ``` AT+CGDCONT? ```
* *Check operator access: `` AT+COPS? ```

Antennas for the pi-hat and their usage are as follows, use the appropriate one for your usage.

![image](https://user-images.githubusercontent.com/48092966/203946348-feb56b25-b176-4143-8724-697afb25a018.png)

Further information on the pi-hat can be found here: [Pi-Hat Documentation](https://www.waveshare.com/wiki/SIM8200EA-M2_5G_HAT#Overview)