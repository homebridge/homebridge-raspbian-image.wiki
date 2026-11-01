If you have a Raspberry Pi running the Homebridge Raspberry Pi image you can easily install [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) using the `hb-config` command.

### Update `hb-config`

You will need to update `hb-config` before installing AdGuard Home.

To update `hb-config` run:

```
sudo hb-config
```

Then select the `Update` option.


### Install AdGuard Home

To install AdGuard Home run:

```
sudo hb-config
```

This will bring up this screen, select `Extra Packages`:

![hb-config-home](https://user-images.githubusercontent.com/3979615/76748581-22ebee80-67cf-11ea-9f56-3fd2397ec641.png)


Select `AdGuard Home`:

![adguard-home-homebridge](https://user-images.githubusercontent.com/3979615/122199806-c8fc3c00-cedd-11eb-8f5e-b0a18e41bff4.png)

Choose `Yes`:

![adguard-home-homebridge-yes](https://user-images.githubusercontent.com/3979615/122199968-f0eb9f80-cedd-11eb-8b4c-bff7d259ec4b.png)

AdGuard Home will now install.

### Open AdGuard Home Interface

Once installation is complete go to the address displayed on the screen to finish setting up AdGuard Home.

For example, `http://homebridge.local:3000`.

When prompted, set the admin web interface port to `3000` as shown below, and leave the DNS port on `53`. Do not use port `80`, as this is used by the Homebridge UI:

![image](https://user-images.githubusercontent.com/3979615/122200329-488a0b00-cede-11eb-92ff-359edd20b1d9.png)

Follow the prompts to finish installation.

### Uninstall AdGuard Home

To uninstall AdGuard Home, run `sudo hb-config`, select `Extra Packages`, then `AdGuard Home` again. You will be asked if you want to uninstall it.
