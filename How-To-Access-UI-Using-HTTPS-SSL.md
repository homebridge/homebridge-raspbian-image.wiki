Secure HTTPS access for the Homebridge UI is enabled by default. The certificate is self-signed so you will see a browser warning unless you replace the certificates with one from a trusted CA. You can connect to the Homebridge UI via `https://` on port 443 using:

* `https://<your ip or homebridge.local>`

The SSL/TLS certificate and private key are generated on your device the first time you boot the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image).

SSL is handled by Nginx, the config and SSL paths are below:

|                                      | Path                                        |
|--------------------------------------|---------------------------------------------|
| **Homebridge Nginx Config**          | `/etc/nginx/sites-enabled/homebridge.local` |
| **Homebridge Nginx SSL Key**         | `/etc/nginx/ssl/homebridge.local.key`       |
| **Homebridge Nginx SSL Cert**        | `/etc/nginx/ssl/homebridge.local.crt`       |