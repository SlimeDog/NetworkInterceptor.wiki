![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### Overview

🚧 under construction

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
**NetworkInterceptor 2.0.0** was certified for **Spigot** **1.12.2**, **1.13.2**, **1.14.4**, **1.15.2**, **1.16.5**, and **1.17**; and **Paper** **1.16.5** and **1.17**.

**NetworkInterceptor** may or may not work on previous Spigot releases or other non-Spigot variants.

&#128681; Only certified releases are supported.

***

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
