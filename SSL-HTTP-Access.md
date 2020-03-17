Secure HTTPS access for the Homebridge UI is enabled by default. The certificate is self-signed so you will see a browser warning unless you replace the certificates with one from a trusted CA. You can connect to the Homebridge UI via `https://` on port 443 using:

* `https://<your ip or homebridge.local>`

The SSL/TLS certificate and private key are generated on your device the first time you boot the [Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image).