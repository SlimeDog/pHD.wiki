![pHD ▪ Manage holograms with intelligence](https://user-images.githubusercontent.com/17748923/162808644-ed963a10-12da-47a1-ab59-8e6b51858792.png)

<!--
⚠️ **pHD** replaces **[HolographicDisplays:LineTrackerManager](https://github.com/filoghost/HolographicDisplays/blob/master/plugin/src/main/java/me/filoghost/holographicdisplays/plugin/hologram/tracking/LineTrackerManager.java)** with a modified version, in order to manage individual hologram visibility.
-->

### Dependencies

One of the supported hologram providers must be enabled: <br>
&mdash; **[DecentHolograms](https://www.spigotmc.org/resources/96927/)** <br>
&mdash; **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)**

&mdash; **[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)** to manage hologram visibility

### Soft dependencies

&mdash; If **[Citizens](https://dev.bukkit.org/projects/citizens/)** is enabled, **pHD** ensures that player NPCs do not trigger the hologram visibility logic. <br>
&mdash; If **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** is enabled, **pHD** uses **LuckPerms** data to populate tab-completion for the permission option. <br>
&mdash; If **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **[MultiWorld](https://www.spigotmc.org/resources/multiworld.67747/)** is enabled, **pHD** loads after, and processes relevant world manager events, to ensure that all holograms in all worlds are registered.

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
