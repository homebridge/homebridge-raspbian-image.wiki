The Homebridge Raspberry Pi Image uses [NetworkManager](https://help.ubuntu.com/community/NetworkManager) to manage it's WiFi and Ethernet network connections.

The best and easiest way to ensure your Raspberry Pi running Homebridge gets the same IP address each time it starts is to "reserve" the address in your routers DHCP settings. Each router is different so you will need to lookup how to do this for your router elsewhere.

If you still need to set a static IP address on your Raspberry Pi you can follow the instructions below.

- [How To Set A Static IP Address](#how-to-set-a-static-ip-address)
- [Revert Back To DHCP](#revert-back-to-dhcp)

Before you start make sure you have:

* **IP Address**
* **Subnet Mask** - usually `/24` on home networks.
* **Gateway IP address** - this is usually the IP address of your router.
* **DNS Server IP addresses** - this may be the IP address of your router, or you can use `1.1.1.1`, `1.0.0.1` to use CloudFlare's DNS service.

## How To Set A Static IP Address

Run `sudo hb-config` and select the `Networking` option to run the NetworkManager Terminal UI:

This will bring up this screen, select `Edit a connection`:

![nmtui-initial](https://user-images.githubusercontent.com/3979615/76745683-698b1a00-67ca-11ea-99be-814e930dc2b7.png)

Select the connection you wish to set the static IP address for:

![nmtui-select-connection](https://user-images.githubusercontent.com/3979615/76746090-08b01180-67cb-11ea-8821-15b0413e559c.png)

Navigate to the `IPv4 CONFIGURATION` section and change net configuration type to `Manual`.

![nmtui-set-connection-type-manual](https://user-images.githubusercontent.com/3979615/76746248-4f9e0700-67cb-11ea-9dae-d1d1902dcd7d.png)

Then click on `<SHOW>` to expand the IPv4 options.

![nmtui-show](https://user-images.githubusercontent.com/3979615/76746370-82e09600-67cb-11ea-907a-7b962def6094.png)

Fill in the connection details. Don't forget to add the subnet mast to the end of the IP address you assign.

![nmtui-npmtp-static-io](https://user-images.githubusercontent.com/3979615/76746510-bcb19c80-67cb-11ea-8941-596838a75204.png)

Select `OK` then close the NetworkManager Terminal UI. Then reboot your system for changes take effect:

```
sudo reboot
```

## Revert Back To DHCP

To revert your changes, follow the same steps, but change the `IPv4 CONFIGURATION` mode to `Automatic` and remove the assigned IP Address, Gateway and DNS servers.

![nmtui-revert-back-to-dhcp](https://user-images.githubusercontent.com/3979615/76747378-267e7600-67cd-11ea-9752-30ecb6e666c9.png)

Select `OK` then close the NetworkManager Terminal UI. Then reboot your system for changes take effect:

```
sudo reboot
```