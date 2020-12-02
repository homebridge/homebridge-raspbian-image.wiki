When using Homebridge on RPi and you have an Eero router with Homekit enabled, you may run into issues with connecting to the necessary servers.  I kept getting errors similar to this:

[01/12/2020, 19:03:39] [Homebridge UI] Failed to search the npm registry - "getaddrinfo EAI_AGAIN registry.npmjs.org" - see https://git.io/JJSz6 for help.

To resolve the issue, you can start by turning off the Eero secure "Advanced Security" 
![IMG_2344](https://user-images.githubusercontent.com/74872079/100817731-3ba83d00-340e-11eb-913c-cc5e1597bc6c.png)

As well as HomeKit security
![IMG_2345](https://user-images.githubusercontent.com/74872079/100817742-41058780-340e-11eb-92fc-cb012b1b49c9.png)

After doing this, shutdown RPi, reboot router, and restart RPi.  