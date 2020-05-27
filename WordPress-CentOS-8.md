# WordPress asennus CentOS 8

## Asenna kaikki työkalut mitä tarvitset WordPress:iä varten
``` 
dnf install php-mysqlnd php-fpm mariadb-server httpd tar curl php-json
```
## Avaa HTTP ja HTTPS 
```
firewall-cmd --permanent --zone=public --add-service=http 
firewall-cmd --permanent --zone=public --add-service=https
firewall-cmd --reload
```
## Aktivoi Mariadb ja httpd
```
systemctl start mariadb
systemctl start httpd
systemctl enable mariadb
systemctl enable httpd
```
## Määritä Mariadb salasana
```
mysql_secure_installation
```
## Luo uusi tietokanta
```
mysql -u root -p
mysql> CREATE DATABASE wordpress;
mysql> CREATE USER `admin`` IDENTIFIED BY 'pass';
mysql> GRANT ALL ON wordpress.* TO `admin`;
mysql> FLUSH PRIVILEGES;
mysql> exit
```
## Lataa ja asenna WordPress
```
curl https://wordpress.org/latest.tar.gz --output wordpress.tar.gz
$ tar xf wordpress.tar.gz
```


