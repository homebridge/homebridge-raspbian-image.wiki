This guide will walk you through upgrading from an older Homebridge Raspbian Image to the latest version.

## Overview

The upgrade process involves creating a backup of your current setup, flashing the new image to a fresh SD card, and restoring your configuration. This method ensures a clean installation while preserving all your settings, plugins, and HomeKit pairing.

This is also the way to move from the 32-bit image to the recommended 64-bit image. See [[Supported Raspberry Pi Models]].

## What You'll Need

* A new SD card (16GB or larger recommended)
* An SD card reader
* [Raspberry Pi Imager](https://www.raspberrypi.com/software/) or a similar flashing tool
* Access to your current Homebridge UI

## Step 1: Create a Backup

1. Open the Homebridge UI in your web browser.
2. From the side menu, click **Settings**, then select **Backup & Restore**.
3. Click **Backup Now** to save a `.tar.gz` backup file to your computer.
4. Store this file safely - it contains all your Homebridge configuration, plugins, and HomeKit pairing data.

See [Backup and Restore](https://github.com/homebridge/homebridge/wiki/Backup-and-Restore) on the Homebridge wiki for more details.

## Step 2: Prepare the New SD Card

Follow the steps to create a new SD Card image from here - https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started#step-1-download-and-flash-to-sd-card

**Shut down your old Raspberry Pi before you start the new one.** You can do this in the Homebridge UI, from **Power Options**, then **Shutdown OS**. Do not run both at the same time, as they will both use the same HomeKit identity once the backup is restored.

## Step 3: Restore Your Backup
<img align="right" width="400" alt="Welcome Screen" src="https://github.com/user-attachments/assets/3658bac8-dbc9-4d04-8133-dd4a81ce9a64" />

After completing the first boot steps and creating a local administrator account:

1. Open the Homebridge UI in your browser at http://homebridge.local:8581
2. On the *Welcome to Homebridge* screen, select **Restore From Backup** (below the **Get Started** button) and upload your Homebridge backup file.
3. Wait for the restore process to complete and Homebridge to restart.
4. Log in using the Homebridge UI username and password from your old setup.

### What Gets Restored?
When you restore your backup, the following are automatically restored:

✅ HomeKit pairing - No need to re-pair with the Home app<BR>
✅ All plugins - Automatically reinstalled with the same versions<BR>
✅ Plugin configurations - All settings preserved<BR>
✅ Homebridge settings - Port numbers, bridge name, etc.<BR>
✅ User accounts - Homebridge UI login credentials<BR>

## Post-Upgrade Steps

1. Verify all your accessories appear in the Home app
2. Check that all plugins are functioning correctly
3. Update your plugins to the latest versions if desired
4. Optionally, keep your old SD card as a backup
