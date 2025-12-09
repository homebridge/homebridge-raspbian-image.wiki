SSH is enabled by default.

## For Debian Trixie / Homebridge Raspbian Image v1.4.0 or later releases 

The default username is the local administrator account you created during first boot or via customization when preparing the SD card with Raspberry PI Imager.

## For releases before Debian Trixe / Homebridge Raspbian Image v1.4.0

The default username is `pi` with password `raspberry`.

## Next steps

SSH is built into Linux distributions and Mac OS, and is an optional feature in Windows 10. For older Windows versions and mobile devices, third-party SSH clients are available.

**You will need to know the IP address of your device to connect via SSH. See [[How To Find IP Address]] for instructions on how to do this.**

See the following guides for using SSH with the OS on your computer or device:

* [Linux & Mac OS](https://www.raspberrypi.org/documentation/computers/remote-access.html#secure-shell-from-linux-or-mac-os)
* [Windows 10](https://www.raspberrypi.org/documentation/computers/remote-access.html#secure-shell-from-windows-10)

You can also use the `scp` command to copy files from your local computer to your Homebridge Raspberry Pi over a secure ssh connection:

https://www.raspberrypi.org/documentation/computers/remote-access.html#using-secure-copy

---

If you encounter this error, it probably means you re-flashed your SD card since last connecting via SSH.

```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
...
Host key for homebridge.local has changed and you have requested strict checking.
Host key verification failed.
```

To fix this problem, run the following command, replacing `pi@homebridge.local` with the exact username and host you are connecting to:

```
ssh-keygen -R homebridge.local
```
