### strace Notes
```fish
strace /usr/bin/ld -lsasl2
```
```fish
ln -s /usr/local/lib/libsasl2.so /usr/lib/libsasl2.so
```
```fish
/usr/bin/ld -lsasl2
```
---
To trace system calls from commands, ie,
```fish
strace df -h
```

### Useful Links
[some commands working with strace](http://forum.directadmin.com/showthread.php?t=42397)<br />
some useful commands when working with strace, see [🙈](https://www.tecmint.com/strace-commands-for-troubleshooting-and-debugging-linux/)