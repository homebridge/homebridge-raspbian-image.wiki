The **Homebridge Raspberry Pi Image** automatically sets the time from NTP servers using `ntpsec`. Images older than v1.4.0 (before December 2025) used `systemd-timesyncd` instead.

The time zone is also set automatically on each boot, by the `tzupdate` service, based on the location of your internet connection. If you want to choose the time zone yourself, first stop this service from changing it on the next boot:

```
sudo systemctl disable tzupdate
```

Then run `sudo raspi-config` and go to **Localisation Options**, then **Timezone**.

## Problems Caused By Not Having Correct Date / Time

Not having the correct date and time on your device can cause many issues:

* Inability to install or update plugins as the remote server SSL certificate can't be verified.
* Plugins may not be able to talk to remote servers as the SSL certificate can't be verified.
* Logs will show incorrect timestamps.

## Reasons Why Date / Time Might Not Automatically Have Been Set

The date / time not automatically being set may be a symptom of a bigger issue:

* **No internet access.** The Homebridge Raspberry Pi Image requires access to the internet to get the correct time from the NTP servers.
* **Cannot resolve DNS.** Make sure your device is being assigned valid DNS servers:
   * Try running `ping 0.debian.pool.ntp.org` and make sure you get a response.
   * Check your current DNS server by running `cat /etc/resolv.conf`
   * If you have an Eero router, the security settings may be blocking DNS requests see [[How To Fix Eero Router Internet and DNS Connectivity Issues]] for more information.
   * If you need to manually configure the DNS server settings run `sudo nmtui` and edit your network connection
* **Network Firewall Blocking Traffic.** Make sure your network is configured to allow connections to the Debian NTP servers (UDP port 123):
   * `0.debian.pool.ntp.org`
   * `1.debian.pool.ntp.org`
   * `2.debian.pool.ntp.org`
   * `3.debian.pool.ntp.org`
* **Check the `ntpsec` logs.** Run `sudo journalctl -u ntpsec` and look for any errors.

To see which NTP servers your device is using, and whether it can reach them, run:

```
ntpq -p
```

You can restart `ntpsec` to trigger a date/time sync:

```
sudo systemctl restart ntpsec
```

If you need to use a different NTP server, you can set it in the `/etc/ntpsec/ntp.conf` file, then restart `ntpsec`.
