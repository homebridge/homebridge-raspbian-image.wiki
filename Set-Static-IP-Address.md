The Homebridge Raspberry Pi Image uses [NetworkManager](https://help.ubuntu.com/community/NetworkManager) to manage it's WiFi and Ethernet network connections.

The best and easiest way to ensure your Raspberry Pi running Homebridge gets the same IP address each time it starts is to "reserve" the address in your routers DHCP settings. Each router is different so you will need to lookup how to do this for your router elsewhere.

If you still need to set a static IP address on your Raspberry Pi you can follow the instructions below.

Before you start make sure you have:

* **IP Address**
* **Subnet Mask** - usually `/24` on home networks.
* **Gateway IP address** - this is usually the IP address of your router.
* **DNS Server IP addresses** - this may be the IP address of your router, or you can use `1.1.1.1,1.0.0.1` to use CloudFlare's DNS service.

Run `sudo nmcli con show` to get the names of the network connections.

```
sudo nmcli con show

NAME                UUID                                  TYPE      DEVICE
My WiFi SSID        82bcc2b6-f73d-4e9e-bfd8-fb165f355e6e  wifi      wlan0
Wired connection 1  9d4cf8d9-cad7-3185-be24-3091293ecd97  ethernet  eth0
```

If you are wanting to set a static IP address for the WiFi connection, replace "Wired connection 1" with the name shown in the step above.

```bash
sudo nmcli con mod "Wired connection 1" \ # <-- replace with connection name above
  ipv4.method manual \
  ipv4.addr "192.168.1.103/24" \          # <-- desired IP + subnet mask /24
  ipv4.gateway "192.168.1.1" \            # <-- default gateway ip, usually your router IP
  ipv4.dns "1.1.1.1,1.0.0.1"              # <-- dns server IP addresses to use
```

Here's a template you can use without the comments:

> Make sure you repace the details with your own values before running this command!

```bash
sudo nmcli con mod "Wired connection 1" \
  ipv4.method manual \
  ipv4.addr "YOUR_IP_ADDRESS_HERE/24" \
  ipv4.gateway "ROUTER_IP_ADDRESS_HERE" \
  ipv4.dns "1.1.1.1,1.0.0.1"
```

Now `sudo reboot` and your device should have the new IP address assigned.

You can revert this change buy running this command, changing just the network name as required:

```bash
nmcli con mod "Wired connection 1" \
  ipv4.addresses "" \
  ipv4.gateway "" \
  ipv4.dns "" \
  ipv4.dns-search "" \
  ipv4.method "auto"
```