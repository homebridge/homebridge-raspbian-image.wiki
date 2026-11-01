SSH is enabled by default.

## For Debian Trixie / Homebridge Raspbian Image v1.4.0 or later releases 

The username is the local administrator account you created during first boot, or in the customisation step when you prepared the SD card with Raspberry Pi Imager. The password is the one you set for that account.

## For releases before Debian Trixie / Homebridge Raspbian Image v1.4.0

The default username is `pi` with password `raspberry`.

## Next steps

SSH is built into Linux, macOS, and Windows 10 and 11. Open a terminal (or *Command Prompt* / *PowerShell* on Windows) and run this command, replacing `<username>` with your username:

```
ssh <username>@homebridge.local
```

For mobile devices, third-party SSH apps are available.

**If `homebridge.local` does not work, you will need to use the IP address of your device instead. See [[How To Find IP Address]] for instructions on how to find it.**

See the Raspberry Pi guide for more help using SSH:

* [Access a remote terminal with SSH](https://www.raspberrypi.com/documentation/computers/remote-access.html#ssh)

You can also use the `scp` command to copy files from your local computer to your Homebridge Raspberry Pi over a secure SSH connection:

* [Share files with SCP](https://www.raspberrypi.com/documentation/computers/remote-access.html#scp)

---

If you encounter this error, it probably means you re-flashed your SD card since last connecting via SSH.

```
WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
...
Host key for homebridge.local has changed and you have requested strict checking.
Host key verification failed.
```

To fix this problem, run the following command, replacing `homebridge.local` with the exact hostname or IP address you are connecting to:

```
ssh-keygen -R homebridge.local
```
