This guide provides step-by-step instructions to show you how to use the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image) to setup Homebridge on your device.

## Prerequisites

Before getting started, make sure you have the following:

* One of the [supported Raspberry Pi Models](https://github.com/homebridge/homebridge-raspbian-image/wiki/Supported-Raspberry-Pi-Models)
* An 8GB or larger microSD card (16GB or larger, Class 10 or faster, is recommended)
* A Windows, macOS, or Linux computer with an SD card reader

## Step 1: Download and Flash to SD Card

The *Homebridge Raspberry Pi Image* is completely free (no sign up required).

The easiest way to flash the *Homebridge Raspberry Pi Image* to your SD card is to use the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).

<p align="center">
    <img src="https://github.com/homebridge/homebridge-raspbian-image/blob/latest/media/Raspbian%20Image.gif" width="600" height="480">
</p>

These steps are for *Raspberry Pi Imager* v2.0 or later (v2.0.12 at the time of writing).

1. Download and install the latest version of [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Open the *Raspberry Pi Imager* application.
3. In the **Device** tab, select your Raspberry Pi model, then click **Next**. Homebridge is listed for the Raspberry Pi 2 and later. If you do not see it later on, come back and select **No filtering**.
4. In the **OS** tab, scroll down and select the **Other specific-purpose OS** category.
5. Select the **Home automation** category.
6. Select **Homebridge**, then choose your Homebridge image, then click **Next**:
  - **64bit** - For Raspberry Pi 3, 3A+, 3B+, 4, 400, 5, 500, 500+, Zero 2 W and Compute Modules 3, 3+, 4, 4S and 5 (**Recommended**)
  - **32bit** - Only needed for the Raspberry Pi 2 (Not recommended: Node.js is limited to v22, and support will be ending in Spring 2027)
7. In the **Storage** tab, select your SD card, then click **Next**.
8. In the **Customisation** tab, you can choose **Skip customisation**. During first boot you will then be asked to create a local administrator account (this needs a monitor and keyboard). If you do customise:
  - In **User**, set a username and password. You will use these to connect via SSH.
  - In **Remote Access**, turn on **Enable SSH** and choose **Use password authentication**.
  - If you set a **Hostname**, use `homebridge`, so that `http://homebridge.local` keeps working.
9. In the **Writing** tab, check the summary, then click **Write**.

*Raspberry Pi Imager* will now download and flash the latest version of the *Homebridge Raspberry Pi Image* to your SD card, this may take several minutes depending on the speed of your internet connection and SD card.

---

**Advanced users:**

If you wish to use another tool such as [balenaEtcher](https://etcher.balena.io/) or `dd` to flash the Homebridge Raspberry Pi Image, you can manually download the image from our releases page. Download the `image_...-Homebridge-trixie-64bit.zip` file (or the `32bit` file for a Raspberry Pi 2):

<span align="center">

### [Download Latest Version](https://github.com/homebridge/homebridge-raspbian-image/releases/latest)

</span>

## Step 2: First Boot

For the first boot, a monitor and keyboard must be attached so that a local administrator account can be created. This is not needed if you applied customisations in *Raspberry Pi Imager*.

### Ethernet
<img align="right" width="400" alt="Configure Keyboard" src="https://github.com/user-attachments/assets/84c09a29-490b-4e42-b73a-a7d4f9962654" />

1. Power on your device with an Ethernet cable, monitor and keyboard attached.
2. After a few minutes a screen will appear asking you to set up your keyboard, then to create a local administrator account. Please create an account, and remember the password. You will need it if you connect to your Raspberry Pi via SSH in the future.

No additional configuration is required to connect.

### WiFi


Follow these steps to connect your device to WiFi:

1. Power on your device without an Ethernet cable attached, but with a monitor and keyboard attached.
2. After a few minutes a screen will appear asking you to set up your keyboard, then to create a local administrator account. Please create an account, and remember the password. You will need it if you connect to your Raspberry Pi via SSH in the future.
<img align="right" width="400" alt="Create Admin Account" src="https://github.com/user-attachments/assets/3fae64c0-8956-4d0c-b964-e3852ddfa4f9" />
3. Use your mobile phone to scan for new WiFi networks
4. Connect to the hotspot named **Homebridge WiFi Setup**
5. Wait a few moments until the captive portal opens, this portal will allow you to connect the Raspberry Pi to your local WiFi network.

If you enter your WiFi credentials incorrectly the **Homebridge WiFi Setup** hotspot will reappear allowing you to try again.


![](https://user-images.githubusercontent.com/3979615/75397237-7e525b80-594a-11ea-9be0-4f064b6a4178.png)

<details>
<summary>Click here for images older than v1.4.0 (before December 2025)</summary>
<br>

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


</details>

## Step 3: Manage Homebridge

<img align="right" width="400" alt="First Boot" src="https://github.com/user-attachments/assets/9b719cd7-a956-40ec-b1ba-6269dfe39b62" />
The [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge `config.json` and manage other aspects of your Homebridge service.

On most computers and mobile devices, you should be able to access the UI via http://homebridge.local.

The first time you open the UI, you will see the *Welcome to Homebridge* screen. Click **Get Started** and create your Homebridge UI account. This account is separate from the Raspberry Pi account you created during first boot.


If `http://homebridge.local` does not work for you, you will need to find the IP address of your Raspberry Pi another way (see also [[How To Find IP Address]]):

1. Login to your router and find the "connected devices" or "dhcp clients" page to find the IP address that was assigned to the Raspberry Pi.
2. Use an iPhone to access `http://homebridge.local`. Once you have created your account and logged in, you can find the IP address in the **System Information** widget on the **Status** page.
<img align="right" width="400" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">

3. Download the [Fing](https://www.fing.com/) app for [iOS](https://apps.apple.com/app/fing-network-scanner/id430921107) or [Android](https://play.google.com/store/apps/details?id=com.overlook.android.fing) to scan your network to find the IP address of your Raspberry Pi.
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

Using the Homebridge UI, select **Plugins** from the side menu and search for the name of the device or plugin you want to install.

Many plugins will allow you to configure the plugin from the UI without having to manually edit the JSON config file. Plugins that support this feature show a **Plugin Config** option on their card once installed.

If the plugin you have installed requires manual configuration, select **JSON Config** from the side menu. This is where you can edit the Homebridge *config.json* file. The Homebridge UI will syntax check your config, and provide hints as to where the errors are, so don't be too worried about messing things up here.

If you need help understanding the JSON structure of the config file, see [this wiki article](https://github.com/homebridge/homebridge/wiki/Homebridge-Config-JSON-Explained).

Once you have finished configuring your plugin, click the restart button <img src="https://user-images.githubusercontent.com/3979615/78011756-bd336100-738f-11ea-954e-fe8190ddf309.png" height="20px"> found in the top right hand corner to restart the Homebridge process. You will need to restart Homebridge each time you make a change to a plugin's config.

## Further Information

The *Homebridge Raspberry Pi Image* wiki contains detailed information about your setup and instructions on how to further customise your install:

https://github.com/homebridge/homebridge-raspbian-image/wiki
