![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

### Under the covers

Vanilla **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** shows holograms whenever a player is within the standard Minecraft view distance.
**pHD** invokes the HolographicDisplays **[VisibilityManager](https://ci.codemc.io/job/filoghost/job/HolographicDisplays/javadoc/com/gmail/filoghost/holographicdisplays/api/VisibilityManager.html)** to filter hologram visibility for each player, based on **pHD** configuration and per-hologram settings.

**pHD** does not modify the content of the holograms themselves.

### Dependencies

**[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** generates the holograms that are managed by **pHD**.

### Soft dependencies

If **[Citizens](https://dev.bukkit.org/projects/citizens/)** is enabled, **pHD** ensures that player NPCs do not trigger the hologram visibility logic.

If **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** is enabled, **pHD** uses **LuckPerms** data to populate tab-completion for the permission option.

If **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **[MultiWorld](https://www.spigotmc.org/resources/multiworld.67747/)** is enabled, **pHD** loads after, and processes relevant world manager events, to ensure that all holograms in all worlds are registered.

### Build platform

<table>
<tr><td><b>Java</b></td><td><b>Maven</b></td><td><b>Spigot</b></td><td><b>HD</b></tr>
<tr><td> 1.8.0_201 </td><td> 3.6.0 </td><td> 1.15.2 </td><td> 2.4.2 </td></tr>
</table>

### Certification platforms

<table>
<tr><td><b>Java</b></td><td><b>Spigot (Jenkins)</b></td><td><b>HD</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 11.0.6 </td><td> 1.15.2 (2662)         </td><td> 2.4.1 </td><td> 2.0.26-b1856 </td><td> 5.0.72 </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.14.4 final (2502)   </td><td> 2.4.1 </td><td> 2.0.25-b1784 </td><td> 5.0.72 </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.13.2 final (2148-a) </td><td> 2.4.1 </td><td> 2.0.25-b1743 </td><td> 5.0.72 </td><td> 4.1.0-b773 </td></tr>
</table>

&#128681; Reminder: Only [certified releases](https://github.com/SlimeDog/pHD/wiki#version-support) are supported.

### Files in plugins/pHD/

<table>
<tr><td><b>Filename</b>     </td><td> <b>Content</b> </td></tr>
<tr><td> config.yml     </td><td> Fully-commented configuration settings </td></tr>
<tr><td> database.db    </td><td> SQLITE database (storage-type:SQLITE ; see schema below) </td></tr>
<tr><td> database.yml   </td><td> YAML database (storage-type:YAML) </td></tr>
<tr><td> playerUUID.yml   </td><td> YAML database for player-UUID pairs (storage-type:YAML) </td></tr>
<tr><td> messages.yml   </td><td> Localizable in-game and console messages </td></tr>
<tr><td> playerUUID.yml </td><td> YAML player-UUID mapping, used with YAML database </td></tr>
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

CREATE TABLE phd_playerUUID (
        player_UUID VARCHAR(36) UNIQUE NOT NULL,
        player_name VARCHAR(16) NOT NULL,
        PRIMARY KEY (player_name, player_UUID)
        );

CREATE INDEX phd_playerUUIDmap_UUID ON phd_playerUUID ( player_UUID );
CREATE INDEX phd_playerUUIDmap_name ON phd_playerUUID ( player_name );
```
