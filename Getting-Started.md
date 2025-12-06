This guide provides step-by-step instructions to show you how to use the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image) to setup Homebridge on your device.

## Prerequisites

Before getting started, make sure you have the following:

* One of the [supported Raspberry Pi Models](https://github.com/homebridge/homebridge-raspbian-image/wiki/Supported-Raspberry-Pi-Models)
* A 4GB or larger SD card (Class 10 40Mb/s or faster is recommended)
* A Windows, macOS, or Linux computer with an SD card reader

## Step 1: Download and Flash to SD Card

The *Homebridge Raspberry Pi Image* is completely free (no sign up required).

The easiest way to flash the *Homebridge Raspberry Pi Image* to your SD card is to use the [Raspberry Pi Imager](https://www.raspberrypi.org/software/).

<p align="center">
    <img src="https://github.com/homebridge/homebridge-raspbian-image/blob/latest/media/Raspbian%20Image.gif" width="600" height="480">
</p>

1. Download and install the latest version of [Raspberry Pi Imager](https://www.raspberrypi.org/software/).
2. Open the *Raspberry Pi Imager* application.
3. Click **Choose Device**
4. Scroll down and select the **No filtering** option.
5. Click **Choose OS**.
6. Scroll down and select the **Other specific purpose OS** category.
7. Select the **Home assistants and home automation** category.
8. Select **Homebridge**, then choose your Homebridge image.
  - **32bit** - For all RPI Models (Not recommended, support will be ending Spring 2027 )
  - **64bit** - For RPI 3B, 3B+, 3A+, 4B, 400, 5, CM3, CM3+, CM4, CM4S, Zero 2 W (**Recommended**)
9. Click **Choose Storage** and select your SD card.
10. Click **Next**
11. For **Use OS Customisation**, select **No** ( During first boot it will prompt for creation of a local administrator account ).  If you select **Yes**, please supply your customizations, and enable SSH with password authentication.

12. Click **Write**

*Raspberry Pi Imager* will now download and flash the latest version of the *Homebridge Raspberry Pi Image* to your SD card, this may take several minutes depending on the speed of your internet connection and SD card.

---

**Advanced users:**

If you wish to use another tool such as [Etcher](https://www.balena.io/etcher/) or [`dd`](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md) to flash the Homebridge Raspberry Pi Image, you can manually download the image from our releases page:

<span align="center">

### [Download Latest Version](https://github.com/homebridge/homebridge-raspbian-image/releases/latest)

</span>

## Step 2: First boot for Release 1.4.0 or greater

For first boot a monitor and keyboard must be attached so that a local administrator account can be created. ( Not required if Customizations are applied )

### Ethernet
<img align="right" width="400" alt="Configure Keyboard" src="https://github.com/user-attachments/assets/84c09a29-490b-4e42-b73a-a7d4f9962654" />

1. Power on your device with an Ethernet cable, monitor and keyboard attached.
2. After a few minutes a screen will appear requesting keyboard setup, then creation of a local administrator account.  Please create an account, and remember the password.  This will be used if you need to SSH into your RPI in the future.

No additional configuration is required to connect.

### WiFi


Follow these steps to connect your device to WiFi:

1. Power on your device without an Ethernet cable attached, but with a monitor and keyboard attached.
2. After a few minutes a screen will appear requesting keyboard setup, then creation of a local administrator account.  Please create an account, and remember the password.  This will be used if you need to SSH into your RPI in the future.
<img align="right" width="400" alt="Create Admin Account" src="https://github.com/user-attachments/assets/3fae64c0-8956-4d0c-b964-e3852ddfa4f9" />
3. Use your mobile phone to scan for new WiFi networks
4. Connect to the hotspot named **Homebridge WiFi Setup**
5. Wait a few moments until the captive portal opens, this portal will allow you to connect the Raspberry Pi to your local WiFi network.

If you enter your WiFi credentials incorrectly the **Homebridge WiFi Setup** hotspot will reappear allowing you to try again.


![](https://user-images.githubusercontent.com/3979615/75397237-7e525b80-594a-11ea-9be0-4f064b6a4178.png)

## Step 2: Connect To Network ( Release's < 1.4.0 )

#### Ethernet

If you have decided to connect your Raspberry Pi using ethernet, do so before you power on your device for the first time.

No additional configuration is required to connect.

#### WiFi

Follow these steps to connect your device to WiFi:

1. Power on your device without an Ethernet cable attached.
2. Wait 1-2 minutes
3. Use your mobile phone to scan for new WiFi networks
4. Connect to the hotspot named **Homebridge WiFi Setup**
5. Wait a few moments until the captive portal opens, this portal will allow you to connect the Raspberry Pi to your local WiFi network.

If you enter your WiFi credentials incorrectly the **Homebridge WiFi Setup** hotspot will reappear allowing you to try again.


![](https://user-images.githubusercontent.com/3979615/75397237-7e525b80-594a-11ea-9be0-4f064b6a4178.png)

## Step 3: Manage Homebridge

<img align="right" width="400" alt="First Boot" src="https://github.com/user-attachments/assets/9b719cd7-a956-40ec-b1ba-6269dfe39b62" />
The [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge `config.json` and manage other aspects of your Homebridge service.

If you're using macOS or a mobile device, you should be able to access the UI via http://homebridge.local.


If you're using Windows, or `http://homebridge.local` does not work for you, you will need to find the IP address of your Raspberry Pi another way:

1. Login to your router and find the "connected devices" or "dhcp clients" page to find the IP address that was assigned to the Raspberry Pi.
2. Use an iPhone to access `http://homebridge.local`, once you login using the default username and password (admin/admin) you can find the IP address under System Information.
<img align="right" width="400" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">

3. Download the [Fing](https://www.fing.com/) app for [iOS](https://itunes.apple.com/us/app/fing-network-scanner/id430921107?mt=8) or [Android](https://play.google.com/store/apps/details?id=com.overlook.android.fing&hl=en_GB) to scan your network to find the IP address of your Raspberry Pi.
4. As a last resort, if you plug a monitor into your Raspberry Pi, the IP address will be displayed on the attached screen once it has finished booting.

Once you've found your IP address, login to the web interface by going to `http://<ip address of your server>`.



## Step 4: Connect to HomeKit

1. Open the Home <img src="https://user-images.githubusercontent.com/3979615/78010622-4ea1d380-738e-11ea-8a17-e6a465eeec35.png" height="16.42px"> app on your device.
2. Tap the Home tab, then tap <img src="https://user-images.githubusercontent.com/3979615/78010869-9aed1380-738e-11ea-9644-9f46b3633026.png" height="16.42px">.
3. Tap Add Accessory, then scan the QR code shown in the Homebridge UI.

Your bridge does not have any accessories yet, so you may receive a message saying *Additional Set-up Required*, this is ok, as you add plugins they will show up in the Home app without the need to pair again (except for Cameras and TVs).

<p align="center">
  
</p>

## Step 5: Install and Configure Plugins

Using the Homebridge UI, select the **Plugins** tab and search for the name of the device or plugin you want to install.

Many plugins will allow you to configure the plugin from the GUI without having to manually edit the JSON config file. Plugins that support this feature have the *SETTINGS* button shown in their card once installed.

If the plugin you have installed requires manual configuration, go to the **Config** tab. This is where you can edit the Homebridge *config.json* file. The Homebridge UI will syntax check your config, and provide hints as to where the errors are, so don't be to worried about messing things up here.

If you need help understanding the JSON structure of the config file, see [this wiki article](https://github.com/homebridge/homebridge/wiki/Homebridge-Config-JSON-Explained).

Once you have finished configuring your plugin, click the restart button <img src="https://user-images.githubusercontent.com/3979615/78011756-bd336100-738f-11ea-954e-fe8190ddf309.png" height="20px"> found in the top right hand corner to restart the Homebridge process. You will need to restart Homebridge each time you make a change to a plugin's config.

## Further Information

The *Homebridge Raspberry Pi Image* wiki contains detailed information about your setup and instructions on how to further customise your install:

https://github.com/homebridge/homebridge-raspbian-image/wiki
