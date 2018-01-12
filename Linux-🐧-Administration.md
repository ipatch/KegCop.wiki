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
### MySQL
To access the MySQL shell as the root user
```fish
mysql -u root -p
```
To list local MySQL databases on the system
```sql
show databases;
```
To show local permissions a particular user has on a system 📦
```sql
show grants for 'database_user'@'localhost';
```