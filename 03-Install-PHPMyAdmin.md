Easy, 1 command will do this for you:

```apt-get install phpmyadmin```

Installation will require some user input as follows:

Select the web server:

    [*] apache2 

    [ ] lighttpd 

(Press space bar to select apache2, make sure lighttpd is not selected, then press enter)

Answer the following:

    1- Configure database for phpmyadmin with dbconfig-common? <Yes>
    2- Your MySQL root password
    3- Choose a password for the admin user of phpmysql
    4- Password confirmation for admin user of phpmysql

Access PHPMyAdmin in a web browser. The URL should be:

    http://<host ip>/phpmyadmin/

For example:

    http://192.168.0.90/phpmyadmin/

The user name will be ```root``` and the password is the one you defined in ```step 3``` above.
