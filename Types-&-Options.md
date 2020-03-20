![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

## Types & Options

**pHD** supports four hologram types, with different capabilities and uses.

### Types
Display is always subject to the optional restrictions, listed below. For example: a hologram cannot be viewed if the player does not have the required permission.
<table>
<tr><td><b>type</b></td><td><b>parameter</b></td><td><b>value</b></td><td><b>description</b></td></tr>
<tr><td>ALWAYS</td><td>times</td><td>integer</td><td>View the hologram always, subject to optional restrictions.</td></tr>
<tr><td>NTIMES</td><td>times</td><td>integer</td><td>View the hologram a limited number of times.</td></tr>
<tr><td>MCTIME</td><td>time</td><td>hh:mm</td><td>View the hologram at the specified MC time.</td></tr>
<tr><td>IRLTIME</td><td>time</td><td>hh:mm</td><td>View the hologram at the specified IRL time.</td></tr>
</table>

### Options
<table>
<tr><td><b>option</b></td><td><b>value</b></td><td><b>description</b></td></tr>
<tr><td>distance</td><td>number</td><td>View the hologram only within the specified distance, in blocks.</td></tr>
<tr><td>seconds</td><td>integer</td><td>View the hologram for the specified time, in seconds.</td></tr>
<tr><td>permission</td><td>string</td><td>View the hologram only with the specified permission.</td></tr>
</table>

### Examples
```
phd manage hologram_A ALWAYS distance 5
```
Display hologram_A whenever the player moves within 5 blocks of it.
Use case: Create a secret hologram that is viewable only when very near to it.
This is similar to a standard hologram, but with the view distance reduced to 5 blocks.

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
<tr><td rowspan=2>unspecified</td><td rowspan=2>specified</td><td> Activates when the player moves within the default distance</td></tr>
<tr>     <td> Deactivates when the player moves outside the default distance</td></tr>
<tr><td rowspan=2>unspecified</td><td rowspan=2>unspecified</td><td> Activates when the player joins the world, even if outside MC view distance</td></tr>
<tr>     <td>Deactivates when the player leaves the world or disconnects from the server</td></tr>
</table>
<!--
ALWAYS  ACTIVATION MATRIX, supplied by Mart
        D = distance, specified (set explicitly) or default (not set)
        S = seconds, specified (set explicitly) or default (not set)
        P = permissions, specified (set explicitly) or none (not set); if none, P:true for all players
        T = time specified (set explicitly: required for MCTIME/IRLTIME)
        +-------------+-------------+------------------------------------------------------------------------+
        | D specified | S specified | Activates for S seconds when player moves with distance D, if P:true   |
        |             |             | Deactivates after S seconds, regardless of player distance             |
        +-------------+-------------+------------------------------------------------------------------------+
        | D specified | S default   | Activates when player moves within distance D, if P:true               |
        |             |             | Deactivates when player moves beyond distance D                        |
        +-------------+-------------+------------------------------------------------------------------------+
        | D default   | S specified | UNDEFINED, not legitimately possible; probably activates for 1 tick    |
        +-------------+-------------+------------------------------------------------------------------------+
        | D default   | S default   | Activates when player joins the world, if P:true, with MC restrictions |
        |             |             | Deactivates when player leaves the world or disconnects                |
        +-------------+-------------+------------------------------------------------------------------------+
-->