![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Synopsis

```
/phd report NTIMES <player> [page]
```
<> parameters are required. [] parameters are options.

### Description

The **report** command displays player views of **pHD**-managed hologram of type NTIMES.
The output is paged, showing 10 holograms per page.

### Required parameters

* Hologram type: only NTIMES is currently recognized
* Player name

<!-- See [Types & Options](https://github.com/SlimeDog/pHD/wiki/Types-&-Options) for hologram types. -->
Tab-completion is available for all parameters.
Offline player names are cached; type a few characters to trigger tab-completion from the cache.

### Optional parameters

* Page number

### Output

* Hologram name
* Number of times shown
* Maximum number of views configured

### Examples

```
/phd report NTIMES SlimeDog

```

```
/phd report NTIMES SlimeDog

```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).