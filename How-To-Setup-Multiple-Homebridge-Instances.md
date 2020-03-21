Some users like to run multiple instances of Homebridge for various reasons. Adding additional instances of Homebridge when running the *Homebridge Raspbian Image* is quick and simple thanks to the included [`hb-service`](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command) command.

## Before You Start

Make sure you have the following information:

* **Service Name:** A unique service name for your additional instance, this must not contain spaces or special characters. The default Homebridge instance uses the name `homebridge` so you must not use this as the name for additional instances you create.
* **Port:** The port the Homebridge UI will run on, for example, `8582`. The default Homebridge instance runs on port `8581` (unless manually changed).

## Creating Additional Instances

