![pHD ▪ An intelligent manager for HolographicDisplays](https://user-images.githubusercontent.com/17748923/78174761-a2540180-740e-11ea-911b-71d5ffc63910.png)

The [current default configuration file](https://github.com/SlimeDog/pHD/blob/master/src/main/resources/config.yml) may be found on [GitHub](https://github.com/SlimeDog/pHD/blob/master/src/main/resources/config.yml).
The configuration options may be changed to reflect your preferences'

### Configuration parameters
<table>
<tr><td><b>parameter&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><b>default</b></td><td><b>description</b></td></tr>
<tr><td> defaults.activation-distance </td><td> 20 </td><td> The distance at which a hologram may be seen, in blocks. </td></tr>
<tr><td> defaults.show-time </td><td> 15 </td><td> The time a hologram will be displayed, in seconds. </td></tr>
<tr><td> save-frequency </td><td> 60 </td><td> For NTIMES holograms, how frequently player view data are saved to the database, in seconds.

&#128681; The data should not be saved too frequently, to minimize performance impact. Values below 20 will generate a WARN message in the server log.</td></tr>
<tr><td> storage-type </td><td> SQLITE </td><td> Data storage may be either SQLITE or YAML. SQLITE will provide better performance on larger installations. </td></tr>
<tr><td> check-for-updates </td><td> true </td><td> If you do not want available updates announced in the console log, you may disable it. </td></tr>
<tr><td> enable-metrics </td><td> true </td><td> By default, the plugins collects and transmits anonymous statistics to bstats.org. Data collection may be disabled here, or generally in the bStats/config.yml.</td></tr>
<tr><td> debug </td><td> false </td><td> This will print a large amount of debugging information to the console/log. Recommendation: Leave this false unless specifically requested by the pHD support team. </td></tr>
</table>

**Recommendation**: Save a backup of the file before you change it.

### How to

* Edit <u>_plugins/pHD/config.yml_</u> to suit your preferences.
* Reload **pHD** or restart the server.

The configuration file must contain [valid YAML](http://www.yamllint.com).

&#128681; YAML errors in the configuration will cause **pHD** to be disabled.
Check the log, correct the errors and restart the server.