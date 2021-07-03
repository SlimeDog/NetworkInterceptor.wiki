![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

New questions are added to the FAQs when appropriate,
or incorporated directly into the existing documentation.

### Are there an incompatibilities with other plugins?

:warning: **[AAC](https://www.spigotmc.org/resources/aac-advanced-anti-cheat-hack-kill-aura-blocker.6442/)** installs its own custom security manager. **AAC** disables itself when it encounters the **NetworkInterceptor** security manager. **NetworkInterceptor** can run without the security manager enabled, but connection detection is greatly reduced.