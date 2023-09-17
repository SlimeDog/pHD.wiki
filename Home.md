![pHD ▪ Manage holograms with intelligence](https://user-images.githubusercontent.com/17748923/162808644-ed963a10-12da-47a1-ab59-8e6b51858792.png)

Supported Hologram providers: <br> 
&mdash; **[DecentHolograms](https://www.spigotmc.org/resources/96927/)** <br> 
&mdash; **[HolographicDisplays](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**

🚩 Some **pHD** capabilities are supported natively by **[DecentHolograms](https://www.spigotmc.org/resources/96927/)**.
See
[How It Works](https://github.com/SlimeDog/pHD/wiki/How-It-Works)
for more information.

### Overview
Vanilla hologram providers display holograms whenever a player is within the standard Minecraft view distance.
**pHD** adds capabilities to manage individual hologram visibility. 
It adds fine control over hologram visibility and duration, plus permission-based restrictions.
**pHD** does not modify the content of the holograms themselves.
See
[How It Works](https://github.com/SlimeDog/pHD/wiki/How-It-Works)
and
[Technical Details](https://github.com/SlimeDog/pHD/wiki/Technical-Details)
for more information.

**pHD** manages hologram visibility based on a combination of display types and options.
Types include per-player limitation on the number of views, and activation at specific Minecraft or real-world times of day. Options include the visibility duration, acquisition distance, flashing, and permissions restrictions.
Multiple types and options may be associated with any hologram.
See [How It Works](https://github.com/SlimeDog/pHD/wiki/How-It-Works) for supported types and options.

All **pHD** commands are accessible at the console, and in-game with appropriate permissions (default OP). Tab-completion is supported for all commands.
If **LuckPerms** (5.0 or higher) is installed, tab-completion is supported for permissions in **pHD** commands.

All **pHD** messages may be localized. MiniMessage and legacy formats are supported. Message changes take effect on plugin reload or server restart.

Supported data storage types include SQLITE (default) and YAML. Conversion between storage types is supported.

***

### Version Support
**pHD 1.8.0** was certified for **Spigot** **1.20.1** and **Paper** **1.20.1** with **[DecentHolograms 2.8.3](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.3-b257](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.1.0-b652](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.7.0** was certified for **Spigot** **1.19.4** and **Paper** **1.19.4** with **[DecentHolograms 2.8.1](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.3-b256](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b636](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.6.0** was certified for **Spigot** **1.19.4** and **Paper** **1.19.4** with **[DecentHolograms 2.8.1](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.2-b251](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b616](http://ci.dmulloy2.net/job/ProtocolLib/)**.

<!--
**pHD 1.6.0** was certified for **Spigot** **1.19.3** and **Paper** **1.19.3** with **[DecentHolograms 2.7.9](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.1-b244](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b610](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.5.0** was certified for **Spigot** **1.19.3** and **Paper** **1.19.3** with **[DecentHolograms 2.7.8](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.1-b243](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b606](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.5.0** was certified for **Spigot** **1.19.2** and **Paper** **1.19.2** with **[DecentHolograms 2.7.7](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.1-b239](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b605](http://ci.dmulloy2.net/job/ProtocolLib/)**.
-->

**pHD 1.3.0** was certified for **Spigot** **1.18.2** and **Paper** **1.18.2** with **[DecentHolograms 2.3.1](https://www.spigotmc.org/resources/96927/)** or **[HolographicDisplays 3.0.0-b209](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)**, and **[ProtocolLib 5.0.0-b553](http://ci.dmulloy2.net/job/ProtocolLib/)**.

<!--
**pHD 1.2.2** was certified for **Spigot** **1.18.2** and **Paper** **1.18.2** with **[HolographicDisplays 3.0.0-b204](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)** and **[ProtocolLib 4.8.0-b547](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.2.2** was certified for **Spigot** **1.18.1** and **Paper** **1.18.1** with **[HolographicDisplays 3.0.0-b197](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)** and **[ProtocolLib 4.8.0-b540](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.2.1** was certified for **Spigot** **1.18.1** and **Paper** **1.18.1** with **[HolographicDisplays 3.0.0-b194](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)** and **[ProtocolLib 4.8.0-b540](http://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.2.0** was certified for **Spigot** **1.18.1** and **Paper** **1.18.1** with **[HolographicDisplays 3.0.0-b191](https://ci.codemc.org/job/filoghost/job/HolographicDisplays/)** and **[ProtocolLib 4.8.0-b540](http://ci.dmulloy2.net/job/ProtocolLib/)**.
-->

**pHD 1.1.0** was certified for **Spigot** **1.17.1** and **Paper** **1.17.1** with **[HolographicDisplays 2.4.9-b179](https://dev.bukkit.org/projects/holographic-displays/files)** and **[ProtocolLib 4.7.0-b530](https://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.0.4** was certified for **Spigot** **1.16.5** and **Paper** **1.16.5** with **[HolographicDisplays 2.4.6-b163](https://dev.bukkit.org/projects/holographic-displays/files)** and **[ProtocolLib 4.6.0-b492](https://ci.dmulloy2.net/job/ProtocolLib/)**.

<!--
**pHD 1.0.4** will be re-certified with production releases of the listed dependencies, when available.
-->

**pHD 1.0.4** was certified for **Spigot** **1.15.2** with **[HolographicDisplays 2.4.4-b153](https://dev.bukkit.org/projects/holographic-displays/files)** and **[ProtocolLib 4.6.0-b464](https://ci.dmulloy2.net/job/ProtocolLib/)**.

**pHD 1.0.0** was certified for **Spigot** **1.13.2** and **1.14.4** with **[HolographicDisplays 2.4.1](https://dev.bukkit.org/projects/holographic-displays/files)** and **[ProtocolLib 4.5.0](https://www.spigotmc.org/resources/protocollib.1997/history)**.

Based on _ad hoc_ usage, subsequent
**HolographicDisplays development** and **ProtocolLib development** releases are also compatible, but they are not certified.

**pHD** will not be backported to support previous Spigot/Paper releases or other non-Spigot variants; please don't ask.

<!--
**HolographicDisplays 2.3.2** and **HolographicDisplays 2.4.0** should work with compatible Spigot releases,
but only **HolographicDisplays 2.4.1** has been certified.
-->

&#128681; Reminder: Only the latest [certified release](https://github.com/SlimeDog/pHD/wiki#version-support) for each platform is supported.

***

### Metrics
By default, **pHD** collects and transmits anonymous statistics to **bStats**.
<!--
These data include:
* a unique anonymous identifier for the server
* the server operating system, version, and architecture
* the server CPU core count
* the server Java version
* the server Spigot version
* the server mode: online or offline
* the number of players online
* the **pHD** version
-->
Data collection may be disabled in the configuration, or generally in the **bStats** configuration.

We appreciate these usage statistics, and hope that you will leave them enabled.
All information may be publicly viewed on **[bStats](https://bstats.org/plugin/bukkit/pHD/)**.
