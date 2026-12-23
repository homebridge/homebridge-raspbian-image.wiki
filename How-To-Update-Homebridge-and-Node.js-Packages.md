From time to time you will need to update the Node.js runtime and Homebridge package. 

The Homebridge package (installed with `apt`) includes Homebridge, the Homebridge UI and its own copy of Node.js. On the latest image (v2.0.22), this means:

* **64-bit image:** Node.js v24
* **32-bit image:** Node.js v22. Node.js v24 and later do not have 32-bit ARM builds, so the 32-bit image cannot go past v22. Support for 32-bit ends in Spring 2027. To use a newer Node.js, move to the 64-bit image (see [[How to Upgrade to the Latest Homebridge Raspbian Image]]).

## Updating the Homebridge Package

Updating the Homebridge package will also install the recommended version of Node.js.

To update the Homebridge package, you will need to [[connect via SSH |How To Connect Via SSH]] and run:

```
sudo hb-config
```

Then select `Update Homebridge`.

**You cannot run this option from the Homebridge UI Terminal.**

You can also update the package directly with `apt`:

```
sudo apt-get update
sudo apt-get install homebridge
```

Your config and plugins are stored in `/var/lib/homebridge` and are not changed by updates.

## Updating Node.js

You can also update Node.js independently of the Homebridge package:

```
sudo hb-config
```

Then select `Update Node.js`. This runs `hb-service update-node`, which updates Node.js to the latest LTS version.

From the Homebridge UI Terminal, run this instead (without `sudo`):

```
hb-service update-node
```

**On the 32-bit image**, the latest LTS version (v24) cannot be installed, so add the major version to get the latest v22 release instead:

```
sudo hb-service update-node 22
```

`hb-service update-node` will not install a Node.js version older than v22.12.0. Homebridge v2.6.0 and later need v22.20.0 or later. See [How To Update Node.js](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js) on the Homebridge wiki for the supported Node.js versions, and how to choose a major version.
