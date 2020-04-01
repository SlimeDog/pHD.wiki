![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

### Synopsis

```
/phd manage <hologram> ALWAYS [<option value> ...]
/phd manage <hologram> IRLTIME time <value> [<option value> ...]
/phd manage <hologram> MCTIME time <value> [<option value> ...]
/phd manage <hologram> NTIMES times <value> [<option value> ...]
```

### Description

The **manage** initializes **pHD** management of a hologram.
Multiple options may be set simultaneously.
After management is initiated, additional options may be set with the [set](https://github.com/SlimeDog/pHD/wiki/Commands-set) command.

### Required parameters

* hologram
* type
* option(s)

### Options

See [Types & Options](https://github.com/SlimeDog/pHD/wiki/Types-&-Options) for hologram types and options.
Tab-completion is available for all parameters, and will list only legal options.
If **LuckPerms** (5.0 or higher) is installed, tab-completion is available for permissions.

### Output

Success or failure

### Examples

```
/phd manage hologram_A ALWAYS permission multiverse.portal.access.lobby_whitedog
Started managing hologram hologram_A of type ALWAYS: permission=multiverse.portal.access.lobby_whitedog
```

```
/phd manage hologram_B ALWAYS distance 25 seconds 30
Started managing hologram hologram_B of type ALWAYS: seconds=30, distance=25
```

```
/phd manage hologram_C NTIMES times 5
Started managing hologram hologram_C of type NTIMES: times=5
```

```
/phd manage hologram_D ALWAYS flash 1.5
Started managing hologram hologram_D of type ALWAYS: flash=1.5
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).