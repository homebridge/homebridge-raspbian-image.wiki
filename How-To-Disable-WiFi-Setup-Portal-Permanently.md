The Homebridge WiFi Setup portal starts on boot when your device cannot establish a network connection (WiFi or Ethernet) within 20 seconds. If an ethernet connection comes up while the WiFi Setup Portal is running, the portal will be shutdown.

If you want to prevent the WiFi Setup portal from starting when your Raspberry Pi boots run the following command:

```
sudo systemctl disable wifi-connect.service
```
