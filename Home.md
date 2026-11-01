The *Homebridge Raspberry Pi Image* is built on Raspberry Pi OS Lite, based on Debian 13 "Trixie". It is meant to be used as a "headless" server. This means you do not need to keep a monitor, keyboard or mouse connected to your device.

Since the *Homebridge Raspberry Pi Image* runs Raspberry Pi OS, if you are trying to figure out how to do something that is not Homebridge specific, you should search for instructions for recent versions of Raspberry Pi OS (Debian Trixie) elsewhere. The Homebridge project team does not provide support for issues that may arise while installing third party software.

## Quick Start Guide

* [[Getting Started]]

## Updating

* [[How To Update Homebridge and Node.js Packages]]

## SSH / VNC Access

* [[How To Connect Via SSH]]
* ~~[[How To Connect Via VNC]]~~

**Important Notice:** VNC Server support was removed from the Homebridge Raspberry Pi Image in December 2025, soon after the image moved to Debian Trixie, because of compatibility issues. You can still access your Raspberry Pi remotely via SSH, or use the Homebridge web interface at `http://homebridge.local` or your device's IP address.

## Networking

The Homebridge Raspberry Pi Image uses [NetworkManager](https://networkmanager.dev/) to manage network connections.

* [How To Setup WiFi](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started#wifi)
* [[How To Find IP Address]]
* [[How To Reset WiFi]]
* [[How To Disable WiFi Setup Portal]]

## Third Party Apps

* [[How To Install AdGuard Home]]
* [[How To Install Pi Hole]]
* [[How To Install deCONZ for ConBee or RaspBee]]

## SSL / HTTPS

* [[How To Access Homebridge UI via SSL/HTTPS|SSL HTTPS Access]]

## Homebridge Instances

*The [Homebridge Wiki](https://github.com/homebridge/homebridge/wiki) contains more generic Homebridge information and help articles.*

* [How to Add / Remove Homebridge from HomeKit](https://github.com/homebridge/homebridge/wiki/Connecting-Homebridge-To-HomeKit)
* [Homebridge Config JSON Explained](https://github.com/homebridge/homebridge/wiki/Homebridge-Config-JSON-Explained)
* [[How To Enable Debug or Insecure Mode]]
* [How to Backup and Restore Homebridge](https://github.com/homebridge/homebridge/wiki/Backup-and-Restore)

## Useful Commands

| Action                        | Command                                  |
|-------------------------------|------------------------------------------|
| **Restart Command**           | `sudo hb-service restart`                |
| **Stop Command**              | `sudo hb-service stop`                   |
| **Start Command**             | `sudo hb-service start`                  |
| **View Logs Command**         | `sudo hb-service logs`                   |
| **Update Node.js**            | `sudo hb-service update-node`            |
| **Enter Homebridge Shell**    | `sudo hb-shell`                          |
| **Manage Homebridge Server**  | `sudo hb-config`                         |

## Default Settings

|                                         | Default Value                            |
|-----------------------------------------|------------------------------------------|
| **Default Hostname**                    | `homebridge.local`                       |
| **SSH Username**                        | The account you created on first boot, or in Raspberry Pi Imager |
| **SSH Password**                        | The password you set for that account    |

Images older than v1.4.0 (before December 2025) used the username `pi` and password `raspberry`. See [[How To Connect Via SSH]].

## File Paths

|                                      | Path                                                    |
|--------------------------------------|---------------------------------------------------------|
| **Homebridge Config File**           | `/var/lib/homebridge/config.json`                       |
| **Homebridge Storage Folder**        | `/var/lib/homebridge`                                   |
| **Homebridge Plugin Folder**         | `/var/lib/homebridge/node_modules`                      |
| **Node.js Path**                     | `/opt/homebridge/bin/node`                              |
| **Homebridge Systemd Service File**  | `/lib/systemd/system/homebridge.service`                |
| **Homebridge Systemd Override File** | `/etc/systemd/system/homebridge.service.d/override.conf`|
| **Homebridge Nginx Config**          | `/etc/nginx/sites-enabled/homebridge.local`             |
| **Homebridge Nginx SSL Key**         | `/etc/nginx/ssl/homebridge.local.key`                   |
| **Homebridge Nginx SSL Cert**        | `/etc/nginx/ssl/homebridge.local.crt`                   |

## Default Ports

These are the ports that are open / in use on a standard, unmodified installation of the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image).

| Service                               | Port                                           |
|---------------------------------------|------------------------------------------------|
| **SSH**                               | 22                                             |
| **HTTP Nginx -> Homebridge Web UI**   | 80                                             |
| **HTTPS Nginx -> Homebridge Web UI**  | 443                                            |
| **HTTP Homebridge Web UI**            | 8581                                           |
| **Homebridge**                        | 51000-52000 (randomly assigned on first boot)  |
| **Bonjour**                           | 5353/udp
