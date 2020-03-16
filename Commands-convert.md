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

Tab-completion is available for all required parameters.

### Output

Success or failure

### How to

**Recommendation**: Back up the data, and test the procedure in a non-production environment, before executing it on a production server.

* Execute the command.
* Verify that the newly-created target data are consistent with the source data.
  * Use **sqlite3** (or equivalent) to view SQLITE data.
  * Use a text file reader to view YAML data.
* Edit <u>_plugins/pHD/config.yml_</u> to reflect the new data storage type.
* Execute **phd reload** to use the newly-created target data.

### Examples

```
/phd convert SQLITE YAML
Started converting from SQLITE to YAML
Done converting from SQLITE to YAML
```

```
/phd convert YAML SQLITE
Started converting from YAML to SQLITE
Done converting from YAML to SQLITE
```

### Localization

Messages may be localized. See [Localization](https://github.com/SlimeDog/pHD/wiki/Localization).