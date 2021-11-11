If you have a Raspberry Pi running the Homebridge Raspberry Pi image you can easily install deCONZ / Phoscon using the `hb-config` command. This guide will show you how to install deCONZ in a way that does not conflict with any existing Homebridge services.

Ensure your [ConBee I](https://phoscon.de/en/conbee), [ConBee II](https://phoscon.de/en/conbee2), [RasBee I](https://phoscon.de/en/raspbee), or [RasBee II](https://phoscon.de/en/raspbee2) device is plugged in and you have restarted your Raspberry Pi.

### Update `hb-config`

You will need to update `hb-config` before installing AdGuard Home.

To update `hb-config` run:

```
sudo hb-config
```

Then select the `Update` option.

## Install Deconz

To install deCONZ run:

```
sudo hb-config
```

This will bring up this screen, select `Extra Packages`:

![hb-config-home](https://user-images.githubusercontent.com/3979615/76748581-22ebee80-67cf-11ea-9f56-3fd2397ec641.png)

Select `deCONZ / Phoscon`:

> If you don't see the `deCONZ / Phoscon` option you may need to update `hb-config`. You can do this by selecting `Update` on the previous screen.

![hb-config-install-deconz](https://user-images.githubusercontent.com/3979615/83961533-68541f80-a8d7-11ea-8f5b-49987dc55bae.png)

Select `Yes`:

![hb-config-install-deconz-warning](https://user-images.githubusercontent.com/3979615/83961552-abae8e00-a8d7-11ea-8766-dcabab6fa3eb.png)

Choose the type of device you have:

![hb-config-install-deconz-choose-device](https://user-images.githubusercontent.com/3979615/83961579-da2c6900-a8d7-11ea-8c8f-43e97dbbc051.png)

deCONZ will now be installed and any device-specific configuration done. Once complete you will see the following screen:

![hb-config-install-deconz-complete](https://user-images.githubusercontent.com/3979615/83961641-748cac80-a8d8-11ea-814b-28b3bfc7431f.png)

## ConBee Only

No further setup is required.

## RasBee I Only

You will now be prompted to restart your Raspberry Pi.

## RasBee II Only

You will now be prompted to restart your Raspberry Pi. Once your device has restarted you will need to run the following commands to sync the RTC module:

```
sudo hwclock --systohc
sudo hwclock --verbose
```

See https://phoscon.de/en/raspbee2/install#raspbian for further information.

## Connect to Phoscon

You can now configure deCONZ using the Phoscon web app by going to http://homebridge.local:4530 or http://phoscon.de/pwa/.

Note that the default Phoscon port is `4530`.

## Connect Homebridge

You can now use the [homebridge-hue](https://github.com/ebaauw/homebridge-hue) plugin to expose devices to Homebridge and HomeKit.

Example `homebridge-hue` config:

```json
{
    "name": "Hue",
    "hosts": [
        "127.0.0.1:4530"
    ],
    "platform": "Hue"
}
```

## Optional: Access deCONZ GUI

If you need to access the deCONZ GUI to perform more advanced options that are not available via Phoscon, you will need to enable and connect to your Raspberry Pi using VNC.

**See [[How To Connect Via VNC]] for instructions.**

Once connected via VNC, open a terminal window (inside the VNC session) and stop the background deCONZ service by running:

```
sudo systemctl stop deconz
```

Now you can launch the deCONZ GUI by running (this is case sensative):

```
deCONZ
```

Once you have finished, make sure you start the background deCONZ service again:

```
sudo systemctl start deconz
```