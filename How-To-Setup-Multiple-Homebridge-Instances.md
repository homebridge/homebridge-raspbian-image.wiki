Some users like to run multiple instances of Homebridge for various reasons. Adding additional instances of Homebridge when running the [Homebridge Raspbian Image[(https://github.com/homebridge/homebridge-raspbian-image) is quick and simple thanks to the included [`hb-service`](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command) command.

## Before You Start

> These instructions are for users of the *Homebridge Raspbian Image* only. For generic instructions see the [hb-service wiki](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command#multiple-instances). 

Make sure you have the following information:

* **Service Name:** A unique service name for your additional instance, this must not contain spaces or special characters. The default Homebridge instance uses the name `homebridge` so you must not use this as the name for additional instances you create.
* **Port:** A unique port the Homebridge UI will run on, for example, `8582`. The default Homebridge instance runs on port `8581` (unless manually changed).

## Creating Additional Instances

The `hb-service install` command is used to create additional instances.

For example, to create an additional Homebridge instance named `homebridge-two` running on port `8582` you would run the following command:

```
sudo hb-service install --user pi --port 8582 --service-name "homebridge-two" 
```

Once installed you can login to the Homebridge UI and manage your instance by connecting to `http://<Raspberry Pi IP Address>:8582` in your web browser.

**The default user is `admin` with password `admin`.**

## Managing Additional Instances

To manage your secondary instances with `hb-service` you need to pass the `--service-name` flag each time, for example:

> Not providing the `--service-name` option will run the action against the default Homebridge instance instead.

```bash
# stop service
sudo hb-service stop --service-name homebridge-two

# start service
sudo hb-service start --service-name homebridge-two

# restart service 
sudo hb-service restart --service-name homebridge-two

# view logs
sudo hb-service logs --service-name homebridge-two
```

The Homebridge `config.json` is located under `/var/lib/<service-name>`. 

## Removing Additional Instances

To remove additional instances run:

> Warning: Failing to provide the `--service-name` option will uninstall the default Homebridge instance.

```
sudo hb-service uninstall --service-name homebridge-two
```