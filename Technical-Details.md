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

### Certification platforms for pHD 1.5.0 <br>
DH = DecentHolograms <br>
HD = HolographicDisplays
<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>DH</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-08-27 </td><td> 17.0.4 </td><td> Paper 1.19.2-134   </td><td> 2.5.3 </td><td> 3.0.0-b226 </td><td> 5.0.0-b600 </td><td> 2.0.30-b2673 </td><td> 5.4.41 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-08-27 </td><td> 17.0.4 </td><td> Spigot 1.19.2-3576 </td><td> 2.5.3 </td><td> 3.0.0-b226 </td><td> 5.0.0-b600 </td><td> 2.0.30-b2673 </td><td> 5.4.41 </td><td> 4.3.2-b870 </td></tr>
</table>

### Certification platforms for pHD 1.4.0 <br>
DH = DecentHolograms <br>
HD = HolographicDisplays
<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>DH</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-07-28 </td><td> 17.0.4 </td><td> Paper 1.19.2-113   </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b588 </td><td> 2.0.30-b2663 </td><td> 5.4.41 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-07-28 </td><td> 17.0.4 </td><td> Spigot 1.19.2-3564 </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b588 </td><td> 2.0.30-b2663 </td><td> 5.4.41 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-07-28 </td><td> 17.0.4 </td><td> Paper 1.19.1-86    </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b584 </td><td> 2.0.30-b2655 </td><td> 5.4.35 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-07-28 </td><td> 17.0.4 </td><td> Spigot 1.19.1-3555 </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b584 </td><td> 2.0.30-b2655 </td><td> 5.4.35 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-07-10 </td><td> 17.0.3 </td><td> Paper 1.19-58      </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b575 </td><td> 2.0.30-b2606 </td><td> 5.4.30 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-07-10 </td><td> 17.0.3 </td><td> Spigot 1.19-3550   </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b575 </td><td> 2.0.30-b2606 </td><td> 5.4.30 </td><td> 4.3.2-b870 </td></tr>
</table>

### Certification platforms for pHD 1.3.0 <br>
DH = DecentHolograms <br>
HD = HolographicDisplays
<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>DH</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-06-19 </td><td> 17.0.3 </td><td> Paper 1.19-28      </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b569 </td><td> 2.0.30-b2581 </td><td> 5.4.30 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-06-19 </td><td> 17.0.3 </td><td> Spigot 1.19-3534   </td><td> 2.4.2 </td><td>            </td><td> 5.0.0-b569 </td><td> 2.0.30-b2581 </td><td> 5.4.30 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-05-25 </td><td> 17.0.3 </td><td> Paper 1.18.2-302   </td><td> 2.3.1 </td><td> 3.0.0-b209 </td><td> 5.0.0-b553 </td><td> 2.0.29-b2532 </td><td> 5.4.18 </td><td> 4.3.2-b870 </td></tr>
<tr><td> 2022-05-25 </td><td> 17.0.3 </td><td> Spigot 1.18.2-3482 </td><td> 2.3.1 </td><td> 3.0.0-b209 </td><td> 5.0.0-b553 </td><td> 2.0.29-b2532 </td><td> 5.4.18 </td><td> 4.3.2-b870 </td></tr>
</table>

<!--
### Certification platforms for pHD 1.2.2

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-03-06 </td><td> 17.0.2 </td><td> Paper 1.18.2-216   </td><td> 3.0.0-b204 </td><td> 4.8.0-b547 </td><td> 2.0.29-b2491 </td><td> 5.4.9  </td><td> 4.3.2-b868 </td></tr>
<tr><td> 2022-03-05 </td><td> 17.0.2 </td><td> Spigot 1.18.2-3450 </td><td> 3.0.0-b204 </td><td> 4.8.0-b547 </td><td> 2.0.29-b2491 </td><td> 5.4.9  </td><td> 4.3.2-b868 </td></tr>
<tr><td> 2022-02-05 </td><td> 17.0.2 </td><td> Paper 1.18.1-184   </td><td> 3.0.0-b197 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2462 </td><td> 5.3.98 </td><td> 4.3.2-b868 </td></tr>
<tr><td> 2022-02-05 </td><td> 17.0.2 </td><td> Spigot 1.18.1-3423 </td><td> 3.0.0-b197 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2462 </td><td> 5.3.98 </td><td> 4.3.2-b868 </td></tr>
</table>

### Certification platforms for pHD 1.2.1

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-02-03 </td><td> 17.0.2 </td><td> Paper 1.18.1-184   </td><td> 3.0.0-b194 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2462 </td><td> 5.3.98 </td><td> 4.3.2-b868 </td></tr>
<tr><td> 2022-02-03 </td><td> 17.0.2 </td><td> Spigot 1.18.1-3423 </td><td> 3.0.0-b194 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2462 </td><td> 5.3.98 </td><td> 4.3.2-b868 </td></tr>
</table>

### Certification platforms for pHD 1.2.0

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2022-01-14 </td><td> 17.0.1 </td><td> Paper 1.18.1-152   </td><td> 3.0.0-b191 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2448 </td><td> 5.3.98 </td><td> 4.3.2-b867 </td></tr>
<tr><td> 2022-01-14 </td><td> 17.0.1 </td><td> Spigot 1.18.1-3403 </td><td> 3.0.0-b191 </td><td> 4.8.0-b540 </td><td> 2.0.29-b2448 </td><td> 5.3.98 </td><td> 4.3.2-b867 </td></tr>
</table>
-->

### Certification platforms for pHD 1.1.0

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2021-07-21 </td><td> 16.0.2 </td><td> Paper 1.17.1-119 </td><td> 2.4.9-b179 </td><td> 4.7.0-b530 </td><td> 2.0.28-b2358 </td><td> 5.3.53 </td><td> 4.3.1-b856 </td></tr>
<tr><td> 2021-07-21 </td><td> 16.0.2 </td><td> Spigot 1.17.1-3198 </td><td> 2.4.9-b179 </td><td> 4.7.0-b530 </td><td> 2.0.28-b2358 </td><td> 5.3.53 </td><td> 4.3.1-b856 </td></tr>
<tr><td> 2021-06-24 </td><td> 16.0.1 </td><td> Paper 1.17-45 </td><td> 2.4.8-b178 </td><td> 4.7.0-b521 </td><td> 2.0.28-b2329 </td><td> 5.3.48 </td><td> 4.3.1-b847 </td></tr>
<tr><td> 2021-06-24 </td><td> 16.0.1 </td><td> Spigot 1.17-3161 </td><td> 2.4.8-b178 </td><td> 4.7.0-b521 </td><td> 2.0.28-b2329 </td><td> 5.3.48 </td><td> 4.3.1-b847 </td></tr>
</table>

### Certification platforms for pHD 1.0.4

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td><td><b>HD</b></td><td><b>ProtocolLib</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 2021-01-15 </td><td> 11.0.9 </td><td> Paper 1.16.5-418 </td><td> 2.4.6-b163 </td><td> 4.6.0-b492 </td><td> 2.0.27-b2222 </td><td> 5.2.84 </td><td> 4.2.3-b821 </td></tr>
<tr><td> 2021-01-15 </td><td> 11.0.9 </td><td> Spigot 1.16.5-2991 </td><td> 2.4.6-b163 </td><td> 4.6.0-b492 </td><td> 2.0.27-b2222 </td><td> 5.2.84 </td><td> 4.2.3-b821 </td></tr>
<tr><td> 2020-10-13 </td><td> 11.0.8 </td><td> Spigot 1.15.2-2703 </td><td> 2.4.4-b153 </td><td> 4.6.0-b464 </td><td> 2.0.27-b2067 </td><td> 5.1.79 </td><td> 4.1.1-b777 </td></tr>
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
