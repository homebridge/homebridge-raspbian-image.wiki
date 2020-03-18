If you have a Raspberry Pi running the Homebridge Raspberry Pi image you can easily install Pi-Hole using the `homebridge-config` command.

**You should not install Pi-Hole using the Homebridge UI web terminal! Login [[using SSH|How To Connect Via SSH]] instead.**

To install Pi-Hole run:

```
sudo homebridge-config
```

This will bring up this screen, select `Extra Packages`:

![homebridge-config-home](https://user-images.githubusercontent.com/3979615/76748581-22ebee80-67cf-11ea-9f56-3fd2397ec641.png)

Select `Pi-Hole`:

![homebridge-config-extra-packages](https://user-images.githubusercontent.com/3979615/76748655-4020bd00-67cf-11ea-9b05-f89a6b421116.png)

At this point you will receive a warning letting you know the Homebridge UI will no longer be available on port 80 if you proceed. After installation you will need to access the Homebridge UI using **https://** or via port **8581**. 

For example:

* https://homebridge.local
* http://homebridge.local:8581

![homebridge-config-pi-hole-warning](https://user-images.githubusercontent.com/3979615/76748834-8c6bfd00-67cf-11ea-9fc6-997dd42086f6.png)

The Pi-Hole installer will now start. Follow the prompts to finish installation.
