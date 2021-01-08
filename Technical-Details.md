![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

### Dependencies

**[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** generates the holograms that are managed by **pHD**.

**HolographicDisplays** requires **[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)** to modify hologram visibility.

### Soft dependencies

If **[Citizens](https://dev.bukkit.org/projects/citizens/)** is enabled, **pHD** ensures that player NPCs do not trigger the hologram visibility logic.

If **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** is enabled, **pHD** uses **LuckPerms** data to populate tab-completion for the permission option.

If **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **[MultiWorld](https://www.spigotmc.org/resources/multiworld.67747/)** is enabled, **pHD** loads after, and processes relevant world manager events, to ensure that all holograms in all worlds are registered.

<!--
### Build platform

<table>
<tr><td><b>Java</b></td><td><b>Maven</b></td><td><b>Spigot</b></td><td><b>HD</b></tr>
<tr><td> 1.8.0_201 </td><td> 3.6.0 </td><td> 1.15.2 </td><td> 2.4.2 </td></tr>
</table>

### Certification platforms for pHD 1.0.0

<table>
<tr><td><b>Java</b></td><td><b>Spigot</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 11.0.6 </td><td> 1.15.2 (2665) </td><td> 2.4.1 </td><td> 4.5.0 </td><td> 2.0.26-b1871 </td><td> 5.0.72 </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.14.4 final  </td><td> 2.4.1 </td><td> 4.5.0 </td><td> 2.0.25-b1784 </td><td> 5.0.72 </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.13.2 final  </td><td> 2.4.1 </td><td> 4.5.0 </td><td> 2.0.25-b1743 </td><td> 5.0.72 </td><td> 4.1.0-b773 </td></tr>

<tr><td> 11.0.8 </td><td> 1.16.3 (2913) </td><td> 2.4.5-b157 </td><td> 4.6.0-b478 </td><td> 2.0.27-b2113 </td><td> 5.1.107 </td><td> 4.1.1-b789 </td></tr>
<tr><td> 11.0.8 </td><td> 1.16.2 (2860) </td><td> 2.4.5-b157 </td><td> 4.6.0-b464 </td><td> 2.0.27-b2100 </td><td> 5.1.93 </td><td> 4.1.1-b787 </td></tr>
<tr><td> 11.0.8 </td><td> 1.16.1 (2830) </td><td> 2.4.4-b153 </td><td> 4.6.0-b464 </td><td> 2.0.27-b2067 </td><td> 5.1.79 </td><td> 4.1.1-b777 </td></tr>
</table>
-->

### Certification platforms for pHD 1.0.4

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>MC version</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2021-01-06 </td><td> 11.0.9 </td><td> Paper 1.16.4 (392) </td><td> 2.4.6-b163 </td><td> 4.6.0-b492 </td><td> 2.0.27-b2218 </td><td> 5.2.77 </td><td> 4.2.3-b821 </td></tr>
<tr><td> 2021-01-06 </td><td> 11.0.9 </td><td> Spigot 1.16.4 (2979) </td><td> 2.4.6-b163 </td><td> 4.6.0-b492 </td><td> 2.0.27-b2218 </td><td> 5.2.77 </td><td> 4.2.3-b821 </td></tr>
<tr><td> 2020-10-13 </td><td> 11.0.9 </td><td> Spigot 1.16.4 (2941) </td><td> 2.4.5-b161 </td><td> 4.6.0-b482 </td><td> 2.0.27-b2161 </td><td> 5.2.23 </td><td> 4.2.3-b816 </td></tr>
<tr><td> 2020-10-13 </td><td> 11.0.8 </td><td> Spigot 1.15.2 (2703) </td><td> 2.4.4-b153 </td><td> 4.6.0-b464 </td><td> 2.0.27-b2067 </td><td> 5.1.79 </td><td> 4.1.1-b777 </td></tr>
</table>

&#128681; Reminder: Only [certified releases](https://github.com/SlimeDog/pHD/wiki#version-support) are supported.

### Files in plugins/pHD/

<table>
<tr><td><b>Filename</b>     </td><td> <b>Content</b> </td></tr>
<tr><td> config.yml     </td><td> Fully-commented configuration settings </td></tr>
<tr><td> database.db    </td><td> SQLITE database (storage-type:SQLITE ; see schema below) </td></tr>
<tr><td> database.yml   </td><td> YAML database (storage-type:YAML) </td></tr>
<tr><td> messages.yml   </td><td> Localizable in-game and console messages </td></tr>
</table>

### SQLITE schema

```
CREATE TABLE phd_hologram (
        hologram_name VARCHAR(255) NOT NULL,
        hologram_type VARCHAR(16) NOT NULL,
        activation_distance REAL DEFAULT -1.0,
        display_seconds INTEGER DEFAULT -1,
        clock_time VARCHAR(8),
        max_views INTEGER,
        permission VARCHAR(255),
        flash_on REAL DEFAULT -1.0,
        flash_off REAL DEFAULT -1.0,
        PRIMARY KEY (hologram_name, hologram_type)
        );

CREATE INDEX phd_hologram_hindex ON phd_hologram ( hologram_name, hologram_type );

CREATE TABLE phd_player (
        player_UUID VARCHAR(36) NOT NULL,
        hologram_name VARCHAR(255) NOT NULL,
        hologram_type VARCHAR(16) NOT NULL,
        views INTEGER,
        PRIMARY KEY (player_UUID, hologram_name, hologram_type)
        );

CREATE INDEX phd_player_pindex ON phd_player ( player_UUID );
CREATE INDEX phd_player_hindex ON phd_player ( hologram_name, hologram_type );
```
