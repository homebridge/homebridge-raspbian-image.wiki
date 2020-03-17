## Networking

* [How To Setup WiFi](https://github.com/homebridge/homebridge-raspbian-image#wifi-setup)
* [[How To Find IP Address]]
* [[How To Set A Static IP Address]]
* [[How To Reset WiFi]]

## SSH Access

* [[How To Connect Via SSH]]

## Third Party Apps

* [[How To Install Pi Hole]]

## Node.js

* [How To Update Node.js](https://github.com/homebridge/homebridge-raspbian-image#updating-nodejs)

## SSL / HTTPS

Secure HTTPS access for the Homebridge UI is enabled by default. The certificate is self-signed so you will see a browser warning unless you replace the certificates with one from a trusted CA. You can connect to the Homebridge UI via `https://` on port 443 using:

* `https://<your ip or homebridge.local>`

The SSL certificate and private key are generated on your device the first time you boot the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image).

## Useful Commands

| Action                        | Command                                  |
|-------------------------------|------------------------------------------|
| **Restart Command**           | `sudo hb-service restart`                |
| **Stop Command**              | `sudo hb-service stop`                   |
| **Start Command**             | `sudo hb-service start`                  |
| **View Logs Command**         | `sudo hb-service logs`                   |
| **Manage Homebridge Server**  | `sudo homebridge-config`                 |
| **Manage Network Connections**| `sudo nmtui`                             |

## Default Settings

|                                         | Default Value                            |
|-----------------------------------------|------------------------------------------|
| **Default Hostname**                    | `homebridge.local`                       |
| **Default SSH Username**                | `pi`                                     |
| **Default SSH Password**                | `raspberry`                              |
| **Default Homebridge UI Username**      | `admin`                                  |
| **Default Homebridge UI Password**      | `admin`                                  |

## File Paths

|                                      | Path                                        |
|--------------------------------------|---------------------------------------------|
| **Homebridge Config File**           | `/var/lib/homebridge/config.json`           |
| **Homebridge Storage Folder**        | `/var/lib/homebridge`                       |
| **Homebridge Systemd Service File**  | `/etc/systemd/system/homebridge.service`    |
| **Homebridge Systemd Env File**      | `/etc/default/homebridge`                   |
| **Homebridge Nginx Config**          | `/etc/nginx/sites-enabled/homebridge.local` |
| **Homebridge Nginx SSL Key**         | `/etc/nginx/ssl/homebridge.local.key`       |
| **Homebridge Nginx SSL Cert**        | `/etc/nginx/ssl/homebridge.local.crt`       |

## Default Ports

These are the ports that are open / in use on a standard, unmodified installation of the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image).

| Service                               | Port                                           |
|---------------------------------------|------------------------------------------------|
| **SSH**                               | 22                                             |
| **HTTP Nginx -> Homebridge Web UI**   | 80                                             |
| **HTTPS Nginx -> Homebridge Web UI**  | 443                                            |
| **HTTP Homebridge Web UI**            | 8581                                           |
| **Homebridge**                        | 51000-52000 (randomly assigned on first boot)  |