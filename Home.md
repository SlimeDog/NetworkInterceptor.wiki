![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### ⭐  Now available for Spigot, Paper, BungeeCord, Waterfall, and Velocity
### Take control of your network traffic
**NetworkInterceptor** detects and (optionally) blocks outgoing network connections that you might choose not to allow. Examples of the network connections it can detect:​
- Generally required:
  - player authentication (Mojang)
- Generally good:
  - server version check (Minecraft variants: Paper, Spigot, etc.)
  - plugin version check
  - bStats
  - PlaceholderAPI
- Generally not so good:
  - plugin auto-download and install
  - plugin arbitrary code download and execute
  - plugin private data reporting

**NetworkInterceptor** installs a custom security manager and a custom proxy selector into the Java runtime environment which logs and (optionally) blocks outgoing network connections. This allows server administrators easily to monitor the nature of connections made by plugins, and if they desire, prevent them.

⚠️ The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, the security-manager method should be enabled.

### Compatibility issues

⚠️ We are [aware](https://github.com/SlimeDog/NetworkInterceptor/issues/16) that SecurityManager was terminally deprecated in Java 17, meaning that it is scheduled for deletion in a future version of Java, most likely Java 18. This issue will affect NetworkInterceptor on all platforms. Based on preliminary testing with [Java-18 build 29](https://jdk.java.net/18/) and NetworkInterceptor 3.2.1, it appears that this issue will be easily resolved, without change to NetworkInterceptor. Add the following specification to server/proxy start-up
`java -Djava.security.manager=allow`.
This specification was verified to be compatible with Java 17.0.1, as well.

⚠️  **UPDATE:** Prior to 1.17-1605, **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installed its own security manager, which could not be overridden, so only the proxy-selector method could be enabled. Later builds work fine.
<!--
**[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installs its own security manager, which cannot be overridden, so only the proxy-selector method can be enabled. The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, **[Waterfall](https://paper.readthedocs.io/en/latest/waterfall/index.html)** is the recommended alternative.
-->

⚠️ **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager, and disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.

⚠️ **[LagMonitor](https://www.spigotmc.org/resources/lagmonitor.21348/)** installs its own custom security manager, by default. Only one custom security manager may be enabled. The **LagMonitor** security manager can be disabled in `plugins/LagMonitor/config.yml`. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.

<!--
# NetworkInterceptor was conceived when FQDNs (fully-qualified domain names) were
# sufficient to define a network connection target. Times have changed. Today,
# Mojang, Paper, and many plugins are multi-hosted. Numeric IP addresses have
# proliferated to the point that defining a connection target is complicated.
# Cloudflare creates additional complication. This redesign is intended to
# address those issues, by defining multiple ways to define the connections
# that will be monitored and blocked:
# - trusted plugins list
# - FQDN list
#
# A note about SpigotMC premium plugins:
# loadConfig0() makes a call to api.spigotmc.org for anti-piracy protection.
# But since premium plugins are required to work without internet connections
# (per premium guidelines), the outbound call may be safely blocked.
#
# At of 2020-08-01, premium plugins we have tested included:
# - AAC
# - AACAdditionPro
# - AntiAFKPlus
# - ForceResourcepacks aka WorldResourcepacks
# - Panilla
# - PyroWeatherPro
-->

***

### Version Support
**NetworkInterceptor 3.2.1** was certified for
- **Spigot** **1.18.1** and **1.18.2** and **1.19.x**
- **Paper** **1.18.1** and **1.18.2** and **1.19.x**
- **BungeeCord** **1.18-1633** and **1.19-1644**
- **Waterfall** **1.18-480** and **1.19-497** 
- **Velocity** **3.1.2-161**

&#128681; Only the latest [certified release](https://github.com/SlimeDog/NetworkInterceptor/wiki#version-support) for each platform is supported.
Please update to the latest certified **NetworkInterceptor** release and platform release, before proceeding.

**NetworkInterceptor 3.0.0** was certified for
- **Spigot** **1.17.1**
- **Paper** **1.17.1**
- **BungeeCord** **1.17-1596**
- **Waterfall** **1.17-448**

**NetworkInterceptor 2.0.0** was certified for
- **Spigot** **1.13.2**, **1.14.4**, **1.15.2**, **1.16.5**, **1.17.x**
- **Paper** **1.16.5**, **1.17.x**

See [Technical Details](https://github.com/SlimeDog/NetworkInterceptor/wiki/Technical-Details) for more information.

**NetworkInterceptor** will not be back ported to support previous Spigot/Paper releases, or other non-Spigot variants. Please don't ask.

***

<!--
### Metrics
By default, **NetworkInterceptor** collects and transmits anonymous statistics to **bStats**.
These data include:
* a unique anonymous identifier for the server
* the server operating system, version, and architecture
* the server CPU core count
* the server Java version
* the server Spigot version
* the server mode: online or offline
* the number of players online
* the **NetworkInterceptor** version

Data collection may be disabled in the configuration, or generally in the **bStats** configuration.

We appreciate these usage statistics, and hope that you will leave them enabled.
All information may be publicly viewed on **[bStats](https://bstats.org/plugin/bukkit/NetworkInterceptor/11822)**.

***
-->

### Bonus script

This script summarizes log entries. As written, it must be run in the main server directory. Feel free to modify it to suit your needs.

#### Linux
```
INTERCEPT_LOG_FILE="plugins/NetworkInterceptor/intercept.log"
grep --text -e 'Current .* version:' ${INTERCEPT_LOG_FILE}
grep --text -e Intercepted -e Blocked ${INTERCEPT_LOG_FILE} | sed -e 's/.*Intercepted/Intercepted/' -e 's/.*Blocked/Blocked/' | sort -u
```

#### Windows
Please provide an equivalent script for Windows. We will publish it here, with thanks and credit.

***

And we'll never forget: NetworkInterceptor 1.0 was made with ❤️ by Luck. All credit for the original design and implementation belongs to him.
