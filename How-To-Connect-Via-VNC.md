> **Note:** This page is out of date. VNC Server support was removed from the Homebridge Raspberry Pi Image in December 2025, because of compatibility issues with Debian Trixie. The **RealVNC Server** option is no longer in `hb-config`. This page is kept for reference only. You can still access your Raspberry Pi remotely via [[SSH|How To Connect Via SSH]], or use the Homebridge web interface at `http://homebridge.local` or your device's IP address.

The *Homebridge Raspberry Pi Image* is built on Raspberry Pi OS Lite and is intended to be used as a "headless" server - this means there is no "Desktop" to connect to by default. This article showed how to set up the Raspberry Pi Desktop with VNC for remote access on older images.

## Setup

To get started run:

```
sudo hb-config
```

This will bring up this screen, select `Extra Packages`:

![hb-config-home](https://user-images.githubusercontent.com/3979615/76748581-22ebee80-67cf-11ea-9f56-3fd2397ec641.png)

Choose the **RealVNC Server** option:

> If you don't see the `RealVNC Server` option you may need to update hb-config. You can do this by selecting Update on the previous screen.

![hb-config-extra-packages-real-vnc](https://user-images.githubusercontent.com/3979615/83963519-136dd480-a8ea-11ea-8f1f-eb0af320e7fd.png)

Select the **Enable** option:

![hb-config-vnc-enable](https://user-images.githubusercontent.com/3979615/83963532-2b455880-a8ea-11ea-82ea-5586e1e4c938.png)

The Raspbian OS Desktop and RealVNC server will now be installed and configured. Once configured you will see this screen which contains the IP addresses and hostnames you can use in the [RealVNC Viewer](https://www.realvnc.com/download/viewer/).

![hb-config-vnc-success](https://user-images.githubusercontent.com/3979615/83963558-562fac80-a8ea-11ea-97f8-9b602f5b6764.png)

## Connect With RealVNC Viewer

Download and install [RealVNC Viewer](https://www.realvnc.com/download/viewer/). Once installed enter the hostname or ip address of your Raspberry Pi plus the port `5912`.

For example: `homebridge.local:5912`.

![hb-config-vnc-connect-real-vnc](https://user-images.githubusercontent.com/3979615/83963595-9bec7500-a8ea-11ea-9d5d-4c3a367aeb48.png)

Accept the warning that may appear, then enter your `pi` user credentials, these are the same credentials you would use to SSH into your Raspberry Pi. 

The default username is `pi` with password `raspberry`.

<p align="center">
<img src="https://user-images.githubusercontent.com/3979615/83963639-ef5ec300-a8ea-11ea-8fb7-363d3fcff9da.png" alt="hb-config-vnc-connect-real-vnc-credentials" width="500px">
</p>

Once connected you will see the Raspbian Desktop:

![hb-config-vnc-connect-real-vnc-desktop](https://user-images.githubusercontent.com/3979615/83963731-7613a000-a8eb-11ea-9dee-9c08821bf450.png)

## Install Chromium Web Browser

Raspbian Lite does not come with a web browser, if you need one, you can install the Chromium browser by entering the following commands at the terminal:

```
sudo apt update
sudo apt -y install chromium-browser
```

## Further Reading

See https://www.raspberrypi.com/documentation/computers/remote-access.html#vnc
