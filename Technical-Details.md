![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### Compatibility issue

:warning: **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager, and disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the custom security manager enabled, but connection detection is greatly reduced.

### Dependencies

None

### Certification platforms for NetworkInterceptor 2.0.0 on Spigot

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft</b></td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> Spigot 1.17.1-3172 </td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> Spigot 1.17-3170 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> Spigot 1.16.5-3096 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> Spigot 1.15.2-2703 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> Spigot 1.14.4-2502-b </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> Spigot 1.13.2-2148-c </td></tr>
</table>

### Certification platforms for NetworkInterceptor 2.0.0 on Paper

<table>
<tr><td><b>Date</b></td><td><b>Java</b></td><td><b>Minecraft&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </b></td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> Paper 1.17.1-90 </td></tr>
<tr><td> 2021-07-07 </td><td> 16.0.1 </td><td> Paper 1.17-79 </td></tr>
<tr><td> 2021-07-07 </td><td> 11.0.11 </td><td> Paper 1.16.5-776 </td></tr>
</table>

&#128681; Reminder: Only [certified releases](https://github.com/SlimeDog/pHD/wiki#version-support) are supported.

### Files in plugins/NetworkInterceptor/

<table>
<tr><td><b>Filename</b>          </td><td> <b>Content</b> </td></tr>
<tr><td> config.yml              </td><td> Fully-commented configuration settings </td></tr>
<tr><td> sample-allow-config.yml </td><td> Fully-commented sample configuration settings for allow mode </td></tr>
<tr><td> sample-deny-config.yml  </td><td> Fully-commented sample configuration settings for deny mode </td></tr>
</table>
