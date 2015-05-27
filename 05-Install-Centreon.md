download centraon and unzip

```wget https://s3-eu-west-1.amazonaws.com/centreon-download/public/centreon/centreon-2.6.0.tar.gz```

```tar xzf centreon-2.6.0.tar.gz```

Start the installation.

Note that there are several answers that are specific for the installation of SLM Studio.

```cd centreon-2.6.0```

```./install.sh -i```

< bullshit log goes here>

https://documentation.centreon.com/docs/centreon/en/latest/upgrade/from_sources.html

https://documentation.centreon.com/docs/centreon/en/latest/installation/from_sources.html

Fixing installation problems.

Make sure you are root.

Resolve access issues to centreon web directory

    cd /etc/apache2/conf-available
    vi centreon.conf

Replace the two lines (http://forums.monitoring-fr.org/index.php?topic=7931.0):

    Order allow, deny
    Allow from all

by:

    Require all Granted

---not sure the below is required: https://forum.centreon.com/showthread.php/13697-Install-on-CentOS ---

chown apache.nagios -R /usr/local/centreon/www

chmod 755 -R /usr/local/centreon/www


```a2enconf centreon.conf```


SQL Lite module was missing

```sudo apt-get install php5-sqlite```

```service apache2 reload```


webinstall
Monitoring engine: nagios	 
Nagios directory: /usr/share/nagios	 
Nagiostats binary: /usr/sbin/nagios3stats
Nagios image directory: /usr/share/nagios/htdocs/images	

Broker Module: ndoutils	 
Ndomod binary (ndomod.o): /usr/lib/ndoutils/ndomod-mysql-3x.o
