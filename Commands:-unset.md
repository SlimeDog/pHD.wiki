![pHD ▪ Display holograms with intelligence](https://user-images.githubusercontent.com/17748923/162773752-f15a12be-5789-4dc6-aea4-423ae9ef7660.png)

### Synopsis

```
/phd unset <hologram> <type> <option> [<option> ...]
```

### Description

The **unset** copies removes the specified options from a **pHD** hologram.
Multiple options may be unset simultaneously, but at least one option must remain set.
As a special case, a playercount for an NTIMES hologram may be reset to 0.

### Required parameters

* hologram
* type
* option(s)

See [Types & Options](https://github.com/SlimeDog/pHD/wiki/Types-&-Options) for hologram types and options.
Tab-completion is available for all parameters, and will list only legal options.

### Output

Success or failure

### Examples

```
/phd unset hologram_A ALWAYS permission
Unset permission; now using default
```

```
/phd unset hologram_B ALWAYS distance seconds
Unset distance, seconds; now using default
```

```
/phd unset hologram_C NTIMES playercount player_1
Unset playercount of player_1; now 0
```

```
/phd unset hologram_D ALWAYS flash
Unset flash
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).