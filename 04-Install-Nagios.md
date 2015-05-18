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