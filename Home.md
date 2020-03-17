![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Overview
**pHD** manages the display of holograms defined by **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)**,
giving greater control over activation, timing, and permissions.
**pHD** does not modify the content of the holograms themselves.

**HolographicDisplays** shows a hologram whenever a player is within view distance, without restriction. **pHD** manages restrictions based on a combination of display types and options. Display types include number of views, MC time of day, and IRL time of day. Display options include view duration, acquisition distance, and permissions. Multiple types and options may be associated with any hologram. See [Types & Options](https://github.com/SlimeDog/pHD/wiki/Types-&-Options) for more details.

All **pHD** commands are accessible at the console, and in-game with appropriate permissions (default OP). Tab-completion is supported for all commands.

All **pHD** messages may be localized. Message changes take effect on plugin reload or server restart.

Supported data storage types include SQLITE (default) and YAML. Conversion between storage types is supported.

***

### Version Support
**pHD 1.0.x** is certified for **Spigot** **1.13.2**, **1.14.4**, and **1.15.2**; with **[HolographicDisplays 2.4.1](https://dev.bukkit.org/projects/holographic-displays/files)**.
(**HolographicDisplays 2.4.2-b99** was also tested, but it is not a production release, so it is not certified.)

**pHD** may or may not work on previous Spigot releases or non-Spigot variants.

**HolographicDisplays 2.3.2** and **HolographicDisplays 2.4.0** should work, if compatible with the Spigot release, but only **HolographicDisplays 2.4.1** has been certified.

Only certified releases are supported.

***

### Metrics
Anonymous **bStats** metrics are enabled by default. They may be disabled in the configuration. We appreciate the usage statistics, and hope that you will leave them enabled.  
