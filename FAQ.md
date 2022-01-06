![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

New questions are added to the FAQs when appropriate,
or incorporated directly into the existing documentation.

### Are there an incompatibilities with other plugins?

⚠️ We are [aware](https://github.com/SlimeDog/NetworkInterceptor/issues/16) that SecurityManager is terminally deprecated in Java 17, and is scheduled for deletion in a future version of Java, most likely Java 18. As of this posting, the security-manager method functions correctly. Based on preliminary testing with [Java-18 build 29](https://jdk.java.net/18/) and NetworkInterceptor 3.2.1, it appears that this issue is easily resolved. Add the following specification to server/proxy start-up
`java -Djava.security.manager=allow`
without change to NetworkInterceptor 3.2.1. This specification was verified to work correctly with Java 17.0.1, as well.

⚠️ Prior to 1.17-1605, **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installed its own security manager, which could not be overridden, so only the proxy-selector method could be enabled. Later builds work fine.
<!--
⚠️ **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installs its own security manager, which cannot be overridden, so only the proxy-selector method can be enabled. The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, **[Waterfall](https://paper.readthedocs.io/en/latest/waterfall/index.html)** is the recommended alternative.
-->

⚠️ **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager, and disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.

⚠️ **[LagMonitor](https://www.spigotmc.org/resources/lagmonitor.21348/)** installs its own custom security manager, by default. Only one custom security manager may be enabled. The **LagMonitor** security manager can be disabled in plugins/LagMonitor/config.yml. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.


### Should **NetworkInterceptor** be installed on proxies and servers?

**NetworkInterceptor** installation on a proxy does not detect network connections from the servers behind the proxy. **NetworkInterceptor** should be installed on all proxies and servers on which you want to prevent unwanted network connections.
