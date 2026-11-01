The *Homebridge Raspberry Pi Image* can run on recent generations of Raspberry Pi that include built in networking.

| Model                          | Ethernet | WiFi | 32bit | 64bit |
|--------------------------------|----------|------|-------|-------|
| Raspberry Pi 2                 | x        |      | x     |       |
| Raspberry Pi 3                 | x        | x    | x     | x     |
| Raspberry Pi 3 A+              |          | x    | x     | x     |
| Raspberry Pi 3 B+              | x        | x    | x     | x     |
| Raspberry Pi Zero 2 W          |          | x    | x     | x     |
| Raspberry Pi 4 B               | x        | x    | x     | x     |
| Raspberry Pi 400               | x        | x    | x     | x     |
| Raspberry Pi 5                 | x        | x    | x     | x     |
| Raspberry Pi 500 / 500+        | x        | x    | x     | x     |
| Compute Module 3, 3+, 4, 4S, 5 | *        | *    | x     | x     |

\* Networking on a Compute Module depends on the carrier board, and on whether your module has built-in WiFi.

* **The 64-bit image is recommended.** It comes with Node.js v24.
* **The 32-bit image is not recommended.** Node.js v24 and later do not have 32-bit ARM builds, so the 32-bit image is limited to Node.js v22. Support for 32-bit will end in Spring 2027. Only use it on a Raspberry Pi 2, which cannot run the 64-bit image.
* **Raspberry Pi 1 and Raspberry Pi Zero / Zero W / Zero WH are no longer supported.** The last image to support them was [v1.2.4](https://github.com/homebridge/homebridge-raspbian-image/releases/tag/v1.2.4).
* **A Raspberry Pi 3 or later is recommended. The Raspberry Pi 2 and Zero 2 W do work, but will not provide an optimal experience.**

## WiFi Dongles

For devices that do not have built in WiFi, certain dongles / adapters may work, but these are not officially supported by this project.

WiFi Connect has been successfully tested using the following WiFi dongles:

Dongle                                     | Chip
-------------------------------------------|-------------------
[TP-LINK TL-WN722N](https://www.tp-link.com/us/home-networking/usb-adapter/tl-wn722n/) | Atheros AR9271
ModMyPi                                    | Ralink RT3070
[ThePiHut](https://thepihut.com/products/usb-wifi-adapter-for-the-raspberry-pi)          | Ralink RT5370

Given these results, it is probable that most dongles with *Atheros* or *Ralink* chipsets will work.

The following dongles are known **not** to work (as the driver is not friendly with access point mode or NetworkManager):

* Official Raspberry Pi dongle (BCM43143 chip)
* Addon NWU276 (Mediatek MT7601 chip)
* Edimax (Realtek RTL8188CUS chip)

Dongles with similar chipsets will probably not work.