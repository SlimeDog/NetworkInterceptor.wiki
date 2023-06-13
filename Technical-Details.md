![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### Compatibility issues

⚠️ SecurityManager was terminally deprecated in Java 17. This affects NetworkInterceptor on all platforms. Fortunately, the issue is easily resolved, without change to NetworkInterceptor. Add the following specification to server/proxy start-up
`java -Djava.security.manager=allow`.
This specification was verified to be compatible with Java 17.0.1 (and later), Java 18, and Java 19.

<!--
⚠️  **UPDATE:** Prior to 1.17-1605, **[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installed its own security manager, which could not be overridden, so only the proxy-selector method could be enabled. Later builds work fine.
**[BungeeCord](https://www.spigotmc.org/wiki/bungeecord/)** installs its own security manager, which cannot be overridden, so only the proxy-selector method can be enabled. The proxy-selector method does not detect as many connection attempts as the security-manager method. For best results, **[Waterfall](https://paper.readthedocs.io/en/latest/waterfall/index.html)** is the recommended alternative.

⚠️ **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager, and disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.
-->

⚠️ **[LagMonitor](https://www.spigotmc.org/resources/lagmonitor.21348/)** installs its own custom security manager, by default. Only one custom security manager may be enabled. The **LagMonitor** security manager can be disabled in plugins/LagMonitor/config.yml. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.

### Dependencies

None

### Certification platforms for NetworkInterceptor 3.4.0

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2023-06-12 </td><td> 20.0.1  </td><td> 1.20.1-3799 </td><td> pending     </td><td> 1.20-1709 </td><td> 1.19-532  </td><td> 3.2.0-258 </td></tr>
<tr><td> 2023-06-07 </td><td> 20.0.1  </td><td> 1.20-3766   </td><td> 1.20-10     </td><td> 1.20-1709 </td><td> 1.19-532  </td><td> 3.2.0-258 </td></tr>
</table>

### Certification platforms for NetworkInterceptor 3.3.3

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2023-03-19 </td><td> 19     </td><td> 1.19.4-3686 </td><td> 1.19.4-462 </td><td> 1.19-1686 </td><td> 1.19-515  </td><td> 3.2.0-243 </td></tr>
</table>

### Certification platforms for NetworkInterceptor 3.2.1

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2022-12-07 </td><td> 19     </td><td> 1.19.3      </td><td> 1.19.3     </td><td> 1.19-x    </td><td> 1.19-x   </td><td> 3.2.0-x   </td></tr>
<tr><td> 2022-08-06 </td><td> 17.0.4 </td><td> 1.19.2      </td><td> 1.19.2     </td><td> 1.19-1656 </td><td> 1.19-500 </td><td> 3.1.2-169 </td></tr>
<tr><td> 2022-07-28 </td><td> 17.0.4 </td><td> 1.19.1      </td><td> 1.19.1     </td><td> 1.19-1656 </td><td> 1.19-499 </td><td> 3.1.2-162 </td></tr>
<tr><td> 2022-06-07 </td><td> 17.0.2 </td><td> 1.19        </td><td> 1.19       </td><td> 1.19-1644 </td><td> 1.19-497 </td><td> 3.1.2-161 </td></tr>
<tr><td> 2022-03-06 </td><td> 17.0.2 </td><td> 1.18.2-3450 </td><td> 1.18.2-216 </td><td> 1.18-1633 </td><td> 1.18-480 </td><td> 3.1.2-115 </td></tr>
<tr><td> 2022-01-01 </td><td> 17.0.1 </td><td> 1.18.1-3385 </td><td> 1.18.1-121 </td><td> 1.18-1627 </td><td> 1.18-474 </td><td> 3.1.1-98  </td></tr>
</table>

&#128681; Reminder: Only the latest [certified release](https://github.com/SlimeDog/NetworkInterceptor/wiki#version-support) for each platform is supported.
Please update to the latest certified **NetworkInterceptor** release and platform release, before proceeding.

<!--
### Certification platforms for NetworkInterceptor 3.1.5

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2021-11-30 </td><td> 17.0.1 </td><td> 1.18-3332   </td><td> 1.18-10    </td><td>1.18-1615</td><td>1.18-460</td><td>3.1.0</td></tr>
<tr><td> 2021-10-10 </td><td> 16.0.2 </td><td> 1.17.1-3257 </td><td> 1.17.1-325 </td><td>1.17-1607</td><td>1.17-451</td><td>3.0.0</td></tr>
</table>

### Certification platforms for NetworkInterceptor 3.1.3

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2021-08-17 </td><td> 16.0.2 </td><td> 1.17.1-3219 </td><td> 1.17.1-189 </td><td>1.17-1598</td><td>1.17-448</td><td>3.0.0</td></tr>
</table>

&#128681; Reminder: Only the latest [certified release](https://github.com/SlimeDog/NetworkInterceptor/wiki#version-support) for each platform is supported.
Please update to the latest certified **NetworkInterceptor** release and platform release, before proceeding.

### Certification platforms for NetworkInterceptor 3.1.2

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td><td><b>Velocity</b></td></tr>
<tr><td> 2021-07-29 </td><td> 16.0.2 </td><td> 1.17.1-3205 </td><td> 1.17.1-137 </td><td>1.17-1598</td><td>1.17-448</td><td>3.0.0</td></tr>
</table>

### Certification platforms for NetworkInterceptor 3.0.0

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td><td><b>BungeeCord</b></td><td><b>Waterfall</b></td></tr>
<tr><td> 2021-07-20 </td><td> 16.0.2 </td><td> 1.17.1-3188 </td><td> 1.17.1-119 </td><td>1.17-1596</td><td>1.17-448</td></tr>
</table>

### Certification platforms for NetworkInterceptor 2.0.0

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Spigot</b></td><td><b>Paper</b></td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> 1.17.1-3172 </td><td> 1.17.1-90 </td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> 1.17-3170 </td><td> 1.17.1-90 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> 1.16.5-3096 </td><td> 1.16.5-776 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> 1.15.2-2703 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> 1.14.4-2502-b </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> 1.13.2-2148-c </td></tr>
</table>
-->

### Files in plugins/NetworkInterceptor/

<table>
<tr><td><b>Filename</b>          </td><td> <b>Content</b> </td></tr>
<tr><td> config.yml              </td><td> Fully-commented configuration settings </td></tr>
<tr><td> sample-allow-config.yml </td><td> Fully-commented sample configuration settings for allow mode </td></tr>
<tr><td> sample-deny-config.yml  </td><td> Fully-commented sample configuration settings for deny mode </td></tr>
</table>
