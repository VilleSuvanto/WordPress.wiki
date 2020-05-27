# Webmin asennus

## SELinux:sen sulkeminen
```
nano /etc/selinux/config
SELINUX=disabled
```
## Asenna tarvittavat ohjelmat Webmin:iä varten
```
dnf install perl perl-Net-SSLeay openssl perl-Encode-Detect
```
## Lataa ja asenna Webmin 
```
wget https://prdownloads.sourceforge.net/webadmin/webmin-1.930-1.noarch.rpm
rpm -ivh webmin-1.930-1.noarch.rpm
```
