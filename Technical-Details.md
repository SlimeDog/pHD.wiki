![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Under the covers

Vanilla **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** displays holograms whenever a player is within the standard Minecraft view distance.
**pHD** invokes the HolographicDisplays **[VisibilityManager](https://ci.codemc.io/job/filoghost/job/HolographicDisplays/javadoc/com/gmail/filoghost/holographicdisplays/api/VisibilityManager.html)** to filter hologram visibility for each player, based on **pHD** configuration and per-hologram settings.

**pHD** does not modify the content of the holograms themselves.

### Dependencies

**[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** generates the holograms that are managed by **pHD**.

### Soft dependencies

If **[Citizens](https://dev.bukkit.org/projects/citizens/)** is enabled, **pHD** ensures that player NPCs do not trigger the hologram visibility logic.

If **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** is enabled, **pHD** uses **LuckPerms** data to populate tab-completion for the permission option.

If **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **[MultiWorld](https://www.spigotmc.org/resources/multiworld.67747/)** is enabled, **pHD** processes relevant world manager events, so that all holograms in all worlds are registered.

### Build platform

<table>
<tr><td><b>Java</b></td><td><b>Maven</b></td><td><b>Spigot</b></td><td><b>HD</b></tr>
<tr><td> 1.8.0_201 </td><td> 3.6.0 </td><td> 1.15.2 </td><td> 2.4.2 </td></tr>
</table>

### Certification platforms

<table>
<tr><td><b>Java</b></td><td><b>Spigot (Jenkins)</b></td><td><b>HD</b></td><td><b>Citizens</b></td><td><b>LuckPerms</b></td><td><b>MV-Core</b></td></tr>
<tr><td> 11.0.6 </td><td> 1.15.2 (2650)   </td><td> 2.4.1 </td><td> 2.0.26-b1852 </td><td> 5.0.104 </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.14.4 (2502)   </td><td> 2.4.1 </td><td> 2.0.25-b1784 </td><td> 5.0.16  </td><td> 4.1.1-b777 </td></tr>
<tr><td> 11.0.6 </td><td> 1.13.2 (2148-a) </td><td> 2.4.1 </td><td> 2.0.25-b1743 </td><td> 4.4.1   </td><td> 4.1.0-b773 </td></tr>
</table>

&#128681; Reminder: Only [certified releases](https://github.com/SlimeDog/pHD/wiki#version-support) are supported.

### SQLITE schemae

<!-- CREATE TABLE phd_hologram(hologram STRING(255) NOT NULL, type STRING(255) NOT NULL, activation_distance REAL, display_seconds INT, periodic_time STRING, activation_times INT, permission STRING(255), flash_on REAL, flash_off REAL, PRIMARY KEY (hologram, type)); -->
phd_hologram
<table>
<tr><td> <b>attribute</b>    </td><td> <b>type</b>          </td><td> <b>keys</b> </td> </tr>
<tr><td> hologram            </td><td> STRING(255) NOT NULL </td><td> primary </td></tr>
<tr><td> type                </td><td> STRING(255) NOT NULL </td><td> primary </td></tr>
<tr><td> activation_distance </td><td> REAL                 </td><td></td></tr>
<tr><td> display_seconds     </td><td> INT                  </td><td></td></tr>
<tr><td> periodic_time       </td><td> STRING               </td><td></td></tr>
<tr><td> activation_times    </td><td> INT                  </td><td></td></tr>
<tr><td> permission          </td><td> STRING(255)          </td><td></td></tr>
<tr><td> flash_on            </td><td> REAL                 </td><td></td></tr>
<tr><td> flash_off           </td><td> REAL                 </td><td></td></tr>
</table>

<!-- CREATE TABLE phd_player(playerUUID STRING(36) NOT NULL, hologram_id STRING(255), type STRING(255) NOT NULL, ntimes INT, PRIMARY KEY (playerUUID, hologram_id, type)); -->
phd_player
<table>
<tr><td> <b>attribute</b> </td><td> <b>type</b>          </td><td> <b>keys</b> </td> </tr>
<tr><td> playerUUID       </td><td> STRING(36) NOT NULL  </td><td> primary </td></tr>
<tr><td> hologram_id      </td><td> STRING(255)          </td><td> primary </td></tr>
<tr><td> type             </td><td> STRING(255) NOT NULL </td><td> primary </td></tr>
<tr><td> ntimes           </td><td> INT                  </td></tr>
</table>