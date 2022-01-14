![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

Vanilla **[HolographicDisplays](https://dev.bukkit.org/projects/holographic-displays)** shows holograms whenever a player is within the standard Minecraft view distance.
**pHD** modifies the **HolographicDisplays [LineTrackerManager](https://github.com/filoghost/HolographicDisplays/blob/master/plugin/src/main/java/me/filoghost/holographicdisplays/plugin/hologram/tracking/LineTrackerManager.java)** to filter hologram visibility for each player, based on **pHD** configuration and per-hologram settings.

**pHD** does not modify the content of the holograms themselves.

### Display types
**pHD** supports four hologram types, with different capabilities and uses.

Display is always subject to the optional restrictions, listed below. For example: a hologram cannot be viewed if the player does not have the required permission.
<table>
<tr><td><b>type</b></td><td><b>parameter</b></td><td><b>format</b></td><td><b>description</b></td></tr>
<tr><td>ALWAYS</td><td> </td><td> </td><td>View the hologram always, restricted by other options</td></tr>
<tr><td>IRLTIME</td><td>time</td><td>hh:mm</td><td>View the hologram at the specified IRL time, restricted by other options</td></tr>
<tr><td>MCTIME</td><td>time</td><td>hh:mm</td><td>View the hologram at the specified MC time, restricted by other options</td></tr>
<tr><td>NTIMES</td><td>times</td><td>integer</td><td>View the hologram a limited number of times, restricted by other options</td></tr>
</table>

### Display options
<table>
<tr><td><b>option</b></td><td><b>format</b></td><td><b>description</b></td></tr>
<tr><td>distance</td><td>number</td><td>View the hologram only within the specified distance, in blocks</td></tr>
<tr><td>seconds</td><td>integer</td><td>View the hologram for a specified duration, in seconds</td></tr>
<tr><td>flash<br>&nbsp;</td><td>number<br>&nbsp;</td><td>Toggle the hologram on/off at the specified period, in seconds<br>Minimum 1.0; equivalent to flashOn=flashOff</td></tr>
<tr><td>flashOn<br>&nbsp;</td><td>number<br>&nbsp;</td><td>Toggle the hologram on for a specified duration, in seconds<br>Minimum 1.0; must be combined with flashOff</td></tr>
<tr><td>flashOff<br>&nbsp;</td><td>number<br>&nbsp;</td><td>Toggle the hologram off for a specified duration, in seconds<br>Minimum 1.0; must be combined with flashOn</td></tr>
<tr><td>permission</td><td>string</td><td>View the hologram only with the specified permission</td></tr>
</table>

In most cases, the default values for distance and duration are used if specific values are not set. See [Configuration](https://github.com/SlimeDog/pHD/wiki/Configuration). Type ALWAYS is a special case -- see the table below.

### Examples
```
phd manage hologram_A ALWAYS distance 5.5
```
Display hologram_A whenever the player moves within 5.5 blocks of it.
Use case: Create a secret hologram that is viewable only when very near to it.
This is similar to a standard hologram, but with the view distance reduced to 5.5 blocks.

```
phd manage hologram_B NTIMES 3 distance 20
```
Display hologram_B whenever the player moves within 20 blocks of it, but only 3 times. After that, the player cannot see it.
Use case: Create an instructional hologram at a spawn point, that the player sees the first 3 times it is encountered, and never again. Note that the player count can be reset by command. Restricting the acquisition distance helps ensure that the player actually sees the hologram.

```
phd manage hologram_C ALWAYS permission multiverse.portal.access.lobby_world
```
Display hologram_C whenever the player moves within the default view distance, if the player has the required permission.
Use case: Create a portal hologram that is visible only if the player has the associated permission to use the portal.

### Type ALWAYS options combinations
ALWAYS is a special case, depending on whether distance and duration options are specified or unspecified.
The following table explains the effect of the various combinations on hologram activation and deactivation.
In all cases, if a permission is specified, the player must have the required permission.
<table>
<tr><td><b>distance</b></td><td><b>seconds</b></td><td><b>description</b></td></tr>
<tr><td rowspan=2>specified</td><td rowspan=2>specified</td><td>Activates for the specified duration when the player moves within the specified distance</td></tr>
<tr>     <td> Deactivates after the specified duration, regardless of player distance</td></tr>
<tr><td rowspan=2>specified</td><td rowspan=2>unspecified</td><td> Activates when the player moves within the specified distance</td></tr>
<tr>     <td> Deactivates when the player moves outside the specified distance</td></tr>
<tr><td rowspan=2>unspecified</td><td rowspan=2>specified</td><td> Activates for the specified duration, when the player moves within the default distance</td></tr>
<tr>     <td> Deactivates after the specified duration, regardless of player distance</td></tr>
<tr><td rowspan=2>unspecified</td><td rowspan=2>unspecified</td><td> Activates when the player joins the world, even if outside MC view distance</td></tr>
<tr>     <td>Deactivates when the player leaves the world or disconnects from the server</td></tr>
</table>