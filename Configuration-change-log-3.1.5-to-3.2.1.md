![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

⚠️ There is a new top-level node in **NetworkInterceptor** 3.2.1 to support blocked-plugins. These changes must be performed manually; **NetworkInterceptor** does not change the files automatically.

### config.yml
```
79a80,85
> # Blocked plugins
> # No network connections by the listed plugin(s) will be allowed, period.
> # Remove [] on the next line, and add the following line (without the # comment).
> # - pluginName
> blocked-plugins: []
> 
```

### sample-allow-config.yml
```
79a80,85
> # Blocked plugins
> # No network connections by the listed plugin(s) will be allowed, period.
> # Remove [] on the next line, and add the following line (without the # comment).
> # - pluginName
> blocked-plugins: []
> 
```

### sample-deny-config.yml
```
79a80,85
> # Blocked plugins
> # No network connections by the listed plugin(s) will be allowed, period.
> # Remove [] on the next line, and add the following line (without the # comment).
> # - pluginName
> blocked-plugins: []
> 
```

