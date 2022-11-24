The following 5G pi-hat was used: 5G pi-hat [SIM8200EA-M2 5G HAT](https://www.waveshare.com/wiki/SIM8200EA-M2_5G_HAT) for the Raspberry Pi.
For this project the Raspberry Pi 3B+ was used.

It is recommended to use the more convenient [RNDIS dial](https://www.waveshare.net/wiki/SIM820X_RNDIS%E6%8B%A8%E5%8F%B7%E4%B8%8A%E7%BD%91)
    You can burn the latest [Raspberry Pi Raspbian system](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fprotect-za.mimecast.com%2Fs%2FPdEAC1jp84SgLNoNtXEWv-&data=05%7C01%7Cmmbngo003%40myuct.ac.za%7C785708383149421a633b08da39a87d1b%7C92454335564e4ccfb0b024445b8c03f7%7C0%7C0%7C637885693082215278%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=wSb7c8uBj8p1xLtSok17KFIAinLn%2FUhTH5e6y1baybs%3D&reserved=0), reconfigure NDIS dial-up
    Or use the image that has already been configured with the driver [RNDIS dial-up self-starting Raspbian system image (driver installed)](https://eur01.safelinks.protection.outlook.com/?url=https%3A%2F%2Fprotect-za.mimecast.com%2Fs%2FiRsKC2Rq5Wir0zXzh9BdKp&data=05%7C01%7Cmmbngo003%40myuct.ac.za%7C785708383149421a633b08da39a87d1b%7C92454335564e4ccfb0b024445b8c03f7%7C0%7C0%7C637885693082215278%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=W83HtMzh1%2B6HBKF9cYZGNshT%2BX6%2BHR64Y%2FQiB%2FN5b94%3D&reserved=0)

### Installation

'''bash
wget https://www.waveshare.net/w/upload/1/1e/SIM820X_RNDIS.zip

sudo apt-get install python3-pip

sudo pip3 install pyserial
sudo apt-get install unzip
unzip SIM820X_RNDIS.zip
sudo chmod 777 -R SIM820X_RNDIS.py
sudo python3 SIM820X_RNDIS.py
'''