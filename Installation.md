![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

Initial installation should always be performed first on a test server, in order to verify configuration and results. We strongly recommend saving a server backup before proceeding.

* Verify that your server is running a compatible version of Spigot or Paper. See [Version Support](https://github.com/SlimeDog/pHD/wiki#version-support).
* Update [HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays/files) to a compatible version. See [Version Support](https://github.com/SlimeDog/pHD/wiki#version-support).
* Review the release documentation to identify configuration or message changes.
* Download the latest **pHD** jar file.
* Stop the server.
* Remove any previous **pHD** jar file.
* Move the new **pHD** jar file into the <u>_plugins/_</u> directory.
* If the first **pHD** install
  * Start the server to generate the default configuration and message files.
  * Stop the server.
* We recommend SQLITE data storage for performance. If SQLITE is not installed on your server, or if you prefer YAML data storage, edit the configuration file to use YAML
  > storage-type: YAML
* Edit the configuration file to suit your needs. If configuration changes are listed in the release documentation, make appropriate changes to the existing configuration file. See [Configuration](https://github.com/SlimeDog/pHD/wiki/Configuration).
* Edit the messages file to change any messages you choose, or localize to a different language. If message changes are listed in the release documentation, make appropriate changes to the existing messages file. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).
* Start the server.
* Enjoy your hologram management capabilities!