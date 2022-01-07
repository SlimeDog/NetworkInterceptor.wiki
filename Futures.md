![NetworkInterceptor ▪ Monitor and block outgoing network connections](https://user-images.githubusercontent.com/17748923/124051083-a9324100-d9d0-11eb-9ffd-38440c57a0af.png)

### Futures

- We are [aware](https://github.com/SlimeDog/NetworkInterceptor/issues/16) that SecurityManager was terminally deprecated in Java 17, meaning that it is scheduled for deletion in a future version of Java, most likely Java 18. This issue will affect NetworkInterceptor on all platforms. Based on preliminary testing with [Java-18 build 29](https://jdk.java.net/18/) and NetworkInterceptor 3.2.1, it appears that this issue will be easily resolved, without change to NetworkInterceptor. Add the following specification to server/proxy start-up
`java -Djava.security.manager=allow`
This specification was verified to work correctly with Java 17.0.1, as well.


<!--
No additional **NetworkInterceptor** functionality is planned at present, but ideas are always welcome.
-->

Feature requests may be created on [GitHub](https://github.com/SlimeDog/NetworkInterceptor/issues).
