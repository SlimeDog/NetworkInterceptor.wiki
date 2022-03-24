![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### Configuration

⚠️ Upgrading from **NetworkInterceptor** 3.0.0 to 3.1.2:
There two new allowed targets, to support DNS-lookup for proxies.
See the [change log](https://github.com/SlimeDog/NetworkInterceptor/wiki/Configuration-change-log-3.0.0-to-3.1.2).

⚠️ Upgrading from **NetworkInterceptor** 2.0.0 to 3.0.0:
There is only one substantive change (and many changes to comments).
See the [change log](https://github.com/SlimeDog/NetworkInterceptor/wiki/Configuration-change-log-2.0.0-to-3.0.0).

⚠️ Upgrading from **NetworkInterceptor** 1.0 to 2.0.0: Significant configuration changes are required.
See the [change log](https://github.com/SlimeDog/NetworkInterceptor/wiki/Configuration-change-log-1.0-to-2.0.0).

⚠️ Configuration changes must be performed manually; **NetworkInterceptor** does not change the files automatically.

The [current default configuration file](https://github.com/SlimeDog/NetworkInterceptor/blob/master/src/main/resources/config.yml) may be found on [GitHub](https://github.com/SlimeDog/NetworkInterceptor/blob/master/src/main/resources/config.yml). Sample configuration files are provided for [allow mode](https://github.com/SlimeDog/NetworkInterceptor/blob/master/src/main/resources/sample-allow-config.yml) and [deny mode](https://github.com/SlimeDog/NetworkInterceptor/blob/master/src/main/resources/sample-deny-config.yml).
The configuration options may be changed to reflect your preferences


### Configuration parameters
<table>
<tr><td><b>parameter&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><b>default&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</b></td><td><b>description</b></td></tr>
<tr><td> methods </td><td> security-manager<br>proxy-selector </td><td> Either or both may be enabled. Both are recommended.<br>
⚠️ The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, the security-manager method should be enabled.</td></tr>
<tr><td> enable-metrics </td><td> true </td><td> By default, the plugins collects and transmits anonymous statistics to bstats.org. Data collection may be disabled here, or generally in the bStats/config.yml. </td></tr>
<tr><td> mode </td><td> deny </td><td> Allow or deny (block) specified connection targets. </td></tr>
<tr><td> logging.enabled </td><td> true </td><td> Log connection intercepts and blocks. </td></tr>
<tr><td> logging.include-traces </td><td> true </td><td> Include stack traces in the console log. Stack traces are always include in the log file. </td></tr>
<tr><td> logging.mode </td><td> console </td><td> console, file, or all </td></tr>
<tr><td> logging.truncate-file-on-start </td><td> true </td><td> Truncate the intercept log on server start-up &#128681; Added in 3.0.0 </td></tr>
<tr><td> blocking.enabled </td><td> false </td><td> In deny mode, block connections to listed targets. In allow mode, block connections to unlisted targets. </td></tr>
<tr><td> mapping.enabled </td><td> true </td><td> Map IP addresses to preceding FQDN within the configured time. </td></tr>
<tr><td> mapping.timer </td><td> 1000 </td><td> Time in milliseconds for mapping to occur. </td></tr>
<tr><td> trusted-plugins </td><td> none </td><td> List plugins whose connections should be trusted.<br>
⚠️ Velocity may require lowercase plugin names.</td></tr>
<tr><td> targets </td><td> none </td><td> In deny mode, the list of targets that will be blocked. In allow mode, the list of targets that will be allowed. </td></tr>
</table>

**Recommendation**: Save a backup of the file before you change it.

### How to

* Edit <u>_plugins/NetworkInterceptor/config.yml_</u> to suit your preferences.
* Reload **NetworkInterceptor** or restart the server.

The configuration file must contain [valid YAML](http://www.yamllint.com).

&#128681; YAML errors in the configuration will cause **NetworkInterceptor** to revert to defaults.
Errors will be logged to the console on server start-up or plugin reload.

### Use case #1: Allow plugin update checks
We would like to allow plugins to check for updates. We can configure NetworkInterceptor to allow such connections. For example:
```
mode: allow
blocking:
  enabled: true
targets:
  - 'api.github.com'
  - 'api.spiget.org'
  - 'api.spigotmc.org'
```
### Use case #2: Deny plugin update checks
We developed an offline plugin update checker. We do not want plugins to perform update checks from the running server. Unfortunately, all of them do not offer configuration options to disable the checks. We can configure NetworkInterceptor to deny such connections. For example:
```
mode: deny
blocking:
  enabled: true
targets:
  - 'api.github.com'
  - 'api.spiget.org'
  - 'api.spigotmc.org'
```