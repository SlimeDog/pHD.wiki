![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Under the covers

Vanilla **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** displays holograms whenever a player is within the standard Minecraft view distance.
**pHD** invokes the HolographicDisplays **[VisibilityManager](https://ci.codemc.io/job/filoghost/job/HolographicDisplays/javadoc/com/gmail/filoghost/holographicdisplays/api/VisibilityManager.html)** to filter hologram visibility for each player, based on **pHD** configuration and per-hologram settings.

**pHD** does not modify the content of the holograms themselves.

### Soft dependencies

If **[Citizens](https://dev.bukkit.org/projects/citizens/)** is enabled, **pHD** ensures that player NPCs do not trigger the hologram visibility logic.

If **[LuckPerms](https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/)** is enabled, **pHD** uses **LuckPerms** data to populate tab-completion for the permission option.

If **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **[MultiWorld](https://www.spigotmc.org/resources/multiworld.67747/)** is enabled, **pHD** ensures that it processes relevant world manager events, so that holograms in all worlds can be identified.
