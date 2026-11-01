If you have a Raspberry Pi running the Homebridge Raspberry Pi Image and need to disconnect it from your local WiFi network, you can do this by following these steps.

[[Connect via SSH|How To Connect Via SSH]], run `sudo hb-config` and select the `Networking` option to run the NetworkManager Terminal UI. You can also run `sudo nmtui` directly.

This will bring up this screen, select `Edit a connection`:

![nmtui-initial](https://user-images.githubusercontent.com/3979615/76745683-698b1a00-67ca-11ea-99be-814e930dc2b7.png)

Select your WiFi connection from the list and delete it:

![nmtui-delete-wifi](https://user-images.githubusercontent.com/3979615/76748097-495d5a00-67ce-11ea-879a-69bf67ee716d.png)

Confirm you want to delete it:

![nmtui-confirm-delete-wifi](https://user-images.githubusercontent.com/3979615/76748169-62fea180-67ce-11ea-8e24-be0c89097f99.png)

Restart your Raspberry Pi. If it cannot connect to a network within about 20 seconds, the **Homebridge WiFi Setup** hotspot will start, so you can connect it to a new WiFi network. See [Getting Started](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started#wifi) for the steps.
