Use the upnpc command to get your router to forward inbound traffic to a particular machine and port number without having to configure your router.

```
upnpc -a 192.168.1.2 3333 3333 TCP
```

The example above forward traffic on port 3333 to 192.168.1.2