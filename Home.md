![pHD ▪ Manage holograms with intelligence](https://user-images.githubusercontent.com/17748923/162808644-ed963a10-12da-47a1-ab59-8e6b51858792.png)

### 🛑 [End Of Life for SlimeDog/pHD](https://github.com/SlimeDog/pHD/wiki/End-of-Life)

### Version Support
See [Version Support](https://github.com/SlimeDog/pHD/wiki/Version-Support) for a list of certified versions and platforms.

Supported Hologram providers: <br> 
&mdash; **[DecentHolograms](https://www.spigotmc.org/resources/96927/)** <br> 
&mdash; **[FancyHolograms](https://hangar.papermc.io/Oliver/FancyHolograms)** <br> 
🚩 Some **pHD** capabilities are supported natively by hologram providers.
See
[How It Works](https://github.com/SlimeDog/pHD/wiki/How-It-Works)
for more information.

<table><tr><td>
<br>
😢 <a href="https://dev.bukkit.org/projects/holographic-displays">As of 2024-02-29, <b>HolographicDisplays</b> is no longer supported</a>.<br><br>
<b>pHD</b> will support <b>HolographicDisplays</b> official builds through MC 1.20.4.
See <a href="https://github.com/SlimeDog/pHD/wiki/Version-Support">Version Support</a> for more information.
We will support forks only if they are developer-released and developer-supported.<br>
&nbsp;
</td></tr></table>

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
