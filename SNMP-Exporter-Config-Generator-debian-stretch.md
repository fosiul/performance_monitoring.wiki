### Source list for Stretch : -
```
deb http://security.debian.org/debian-security stretch/updates main 
deb http://cdn-aws.deb.debian.org/debian stretch-updates main
deb http://deb.debian.org/debian stretch main contrib non-free
deb-src http://deb.debian.org/debian stretch main contrib non-free
deb http://deb.debian.org/debian stretch-updates main contrib non-free
deb-src http://deb.debian.org/debian stretch-updates main contrib non-free
deb http://ftp.debian.org/debian stable main contrib non-free
```
### Installing necessary file for building snmp Exporter config Generator

```
apt-get install build-essential libsnmp-dev snmp-mibs-downloader golang-1.7

```
### Go version Check

> which go
```/usr/bin/go```
> > 
> go version
```go version go1.7.4 linux/amd64```

