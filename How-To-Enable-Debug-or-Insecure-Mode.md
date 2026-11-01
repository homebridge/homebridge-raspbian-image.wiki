The Homebridge **Debug Mode**, **Insecure Mode** and **Keep Orphans** modes can be set using the [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x).

To access these options, select **Settings** from the side menu, then go to the **Startup & Environment** section.

From here you can toggle these modes as required:

* **Homebridge Debug Mode** (`-D`) - shows more detailed messages in the Homebridge logs. On Homebridge v2, this applies to the main bridge only. Each child bridge has its own debug setting in its bridge settings on the **Plugins** page.
* **Enable UI Accessory Control** (`-I`) - this is insecure mode. It lets you control your accessories from the Homebridge UI. See [Enabling Accessory Control](https://github.com/homebridge/homebridge-config-ui-x/wiki/Enabling-Accessory-Control).
* **Keep Accessories Of Uninstalled Plugins** (`-K`) - this is keep orphans mode. It keeps a plugin's accessories in the cache after the plugin is uninstalled. This is useful if you plan to reinstall the plugin later.

Restart Homebridge after you change these settings.

![hb-service-homebridge-settings](https://user-images.githubusercontent.com/3979615/77287677-3dbbe700-6d2a-11ea-834f-660ddbc845ab.png)
