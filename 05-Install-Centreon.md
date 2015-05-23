download centraon and unzip

```wget https://s3-eu-west-1.amazonaws.com/centreon-download/public/centreon/centreon-2.6.0.tar.gz```

```tar xzf centreon-2.6.0.tar.gz```

Start the installation.

Note that there are several answers that are specific for the installation of SLM Studio.

```cd centreon-2.6.0```

```./install.sh -i```

< bullshit log goes here>

Fixing installation problems.

Make sure you are root.

```a2enconf centreon.conf```

```service apache2 reload```