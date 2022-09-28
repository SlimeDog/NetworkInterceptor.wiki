![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

New questions are added to the FAQs when appropriate,
or incorporated directly into the existing documentation.

### Are there an incompatibilities with other plugins?

⚠️ SecurityManager was terminally deprecated in Java 17. This affects NetworkInterceptor on all platforms. Fortunately, the issue is easily resolved, without change to NetworkInterceptor. Add the following specification to server/proxy start-up
`java -Djava.security.manager=allow`.
This specification was verified to be compatible with Java 17.0.1 (and later), Java 18, and Java 19.

⚠️ Prior to 1.17-1605, **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installed its own security manager, which could not be overridden, so only the proxy-selector method could be enabled. Later builds work fine.
<!--
⚠️ **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installs its own security manager, which cannot be overridden, so only the proxy-selector method can be enabled. The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, **[Waterfall](https://paper.readthedocs.io/en/latest/waterfall/index.html)** is the recommended alternative.
-->

⚠️ **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager, and disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced. AAC integration is no longer supported.

⚠️ **[LagMonitor](https://www.spigotmc.org/resources/lagmonitor.21348/)** installs its own custom security manager, by default. Only one custom security manager may be enabled. The **LagMonitor** security manager can be disabled in plugins/LagMonitor/config.yml. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.


### Should **NetworkInterceptor** be installed on proxies and servers?

**NetworkInterceptor** installation on a proxy does not detect network connections from the servers behind the proxy. **NetworkInterceptor** should be installed on all proxies and servers on which you want to prevent unwanted network connections.
