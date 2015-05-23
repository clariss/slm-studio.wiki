Become root:

```sudo su```

Install Nagios 3 package:

```apt-get -y install nagios3```

The installation will require some user input. Enter a s follows:

1. Nagios admin password
2. password confirmation


Finalize the installation, install nagios plugins and ndoutils to connect to MySQL

    apt-get install nagios-nrpe-plugin  
    apt-get install ndoutils-nagios3-mysql

Configuring ndoutils-nagios3-mysql answers:

1. YES
2. MySQL root password
3. ndoutils Db password
4. confirm password

Verify Nagios configuration file (nagios.cfg)

```/usr/sbin/nagios3 -v /etc/nagios3/nagios.cfg```


Verify the installation:

```http://<ip address>/nagios3```

Enter:

    user name: nagiosadmin 
    password: [as entered in 1. Nagios admin password] 


Enable NDOUTILS (to connect Nagios3 to the MySQL database):

Edit /etc/nagios3/nagios.cfg and change or append the following line:

    broker_module=/usr/lib/ndoutils/ndomod-mysql-3x.o config_file=/etc/nagios3/ndomod.cfg

Restart Nagios3:

    /etc/init.d/nagios3 restart


After configuring Nagios to use the NDO utilities broker module, you have to enable the NDO utilities daemon.  

Edit /etc/default/ndoutils and change the setting below:

    ENABLE_NDOUTILS=1

and start the daemon:

    /etc/init.d/ndoutils start
