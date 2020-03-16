![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/76725878-c7592c80-670c-11ea-85ca-039a78baa3f1.png)

### Commands: convert

The storage type may be changed by the following procedure:

* Execute the command phd convert <sourceStorageType> <targetStorageType>
* Tab-completion is available.
* Verify that the newly-created target data are consistent with the source data.
* Use sqlite3 (or equivalent) to view SQLITE data.
* Use a file reader to review YAML data.
* Edit plugins/pHD/config.yml to change storage-type.
* Legal values are SQLITE and YAML.
* Execute the command phd reload
* Of course, data should be backed up, and the procedure should be tested and verified, before application to a production server.