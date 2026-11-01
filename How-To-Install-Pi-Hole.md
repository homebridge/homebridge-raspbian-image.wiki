If you have a Raspberry Pi running the Homebridge Raspberry Pi image you can easily install [Pi-hole](https://pi-hole.net/) using the `hb-config` command. It runs the official Pi-hole installer.

**You should not install Pi-hole using the Homebridge UI web terminal! Login [[using SSH|How To Connect Via SSH]] instead.**

You should take a backup of your Homebridge instance using the Homebridge UI before you start.

To install Pi-hole run:

```
sudo hb-config
```

This will bring up this screen, select `Extra Packages`:

<img width="979" height="506" alt="hb-config" src="https://github.com/user-attachments/assets/88f4a30d-e2cf-4804-949f-632973519708" />


Select `Pi-hole`:

<img width="979" height="506" alt="hb-config-extra-packages" src="https://github.com/user-attachments/assets/ca92bbb2-30b0-40c9-9e1a-f7a299651eb6" />

At this point you will receive a warning letting you know the Homebridge UI will no longer be available on port 80 if you proceed. After installation you will need to access the Homebridge UI using **https://** or via port **8581**. 

For example:

* https://homebridge.local
* http://homebridge.local:8581

<img width="979" height="506" alt="hb-config-pi-hole-warning" src="https://github.com/user-attachments/assets/f22ef34c-0e54-4eab-85b2-d774325ab679" />

The Pi-hole installer will now start. Follow the prompts to finish installation.

When it has finished, you can open the Pi-hole admin page at `http://homebridge.local/admin`.

<img width="979" height="506" alt="Okay" src="https://github.com/user-attachments/assets/f2c891f6-9ee9-4b2b-8b7b-15f59cabfc91" />

