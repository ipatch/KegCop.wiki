To add an existing Linux system user to a existing group
```fish
usermod -a -G <name_of_group> <name_of_user>
```
Example
```fish
usermod -a -G prettyladies diana
```

### PHP Related Info
To restart the PHP service / process
```fish
/etc/init.d/php5-fpm restart
```

### Nginx
To restart nginx web server
```fish
service nginx restart
```
### Mysql
To access the mysql shell as the root user
```fish
mysql -u root -p
```