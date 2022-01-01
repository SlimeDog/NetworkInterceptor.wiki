![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

⚠️ There two new allowed targets in **NetworkInterceptor** 3.1.5 to support DNS-lookup for proxies. These changes must be performed manually; **NetworkInterceptor** does not change the files automatically.

### sample-allow-config.yml
```
110,112c110,112
<   # Metrics services
<   - 'bstats.org'
<   - 'mcstats.spigotmc.org'
---
>   # OpenDNS: Required for proxies
>   - '208.67.220.220'
>   - '208.67.222.222'
115a116,119
> 
>   # Metrics services
>   - 'bstats.org'
>   - 'mcstats.spigotmc.org'
```
