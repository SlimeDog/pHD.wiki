![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Commands: convert

```
/phd convert <sourceStorageType> <targetStorageType>
```

### Description

The **convert** copies data between storage types.
SQLITE and YAML storage types are supported.

The database file for the sourceStorageType must exist.

### Required parameters

* sourceStorageType
* targetStorageType

### Output

Success or failure

### How to

* Execute the command
* Verify that the newly-created target data are consistent with the source data.
* Use sqlite3 (or equivalent) to view SQLITE data.
* Use a file reader to review YAML data.
* Edit plugins/pHD/config.yml to change storage-type.
* Legal values are SQLITE and YAML.
* Execute the command phd reload


**Recommendation**: Backup the data, and test the procedure in a non-production environment, before executing on a production server.

### Examples

```
/phd convert

```

```
/phd convert
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).