#### Dependancies

- PowerDNS Authoritative Server
- memcache
- Python3.4.3+
- pyyaml
- python3-memcached
- python-daemon-3K

First, make sure you have Python**3.4.3+** and memcache installed and running.

#### Install PowerDNS Authoritative Server

PowerDNS needs to be built with Remote Backend support, example installation from source(requires Boost libraries):

```shell
PDNS_VERSION=3.4.6

# download and build pdns
wget -P /tmp/ https://downloads.powerdns.com/releases/pdns-${PDNS_VERSION}.tar.bz2
tar -xvf /tmp/pdns-${PDNS_VERSION}.tar.bz2 -C /tmp
cd /tmp/pdns-${PDNS_VERSION}
./configure --with-modules="remote" && make -j 8 && make install

# install pdns init script
cp pdns/pdns /etc/init.d/

# add pdns to start-up 
chkconfig --add pdns

# clean up
rm -rf /tmp/pdns-${PDNS_VERSION}.tar.bz2 /tmp/pdns-${PDNS_VERSION}
```

#### Install Polaris GSLB
```
git clone https://github.com/polaris-gslb/polaris-gslb.git
cd polaris-gslb
python3 setup.py install
```
This should also install pyyaml, python3-memcached and python-daemon-3K libraries via PIP.

The following directory structure is created:
```
/opt/polaris/
├── bin
│   ├── check-pdns
│   ├── check-polaris-health
│   ├── get-generic-state
│   ├── get-heartbeat
│   ├── get-ppdns-state
│   ├── polaris-health
│   └── polaris-pdns
├── etc
│   ├── pdns.conf.dist
│   ├── polaris-health.yaml.dist
│   ├── polaris-lb.yaml.dist
│   ├── polaris-pdns.yaml.dist
│   └── polaris-topology.yaml.dist
└── run
```

Install the Polaris-specific PDNS configuration file
```shell
cp /opt/polaris/etc/pdns.conf.dist /usr/local/etc/pdns.conf
```

Set a correct path to python3 executable in /usr/local/etc/pdns.conf `remote-connection-string` parameter

Copy /opt/polaris/etc/*.dist files into *.yaml or create new ones and configure:

- polaris-lb.yaml - LB configuration
- polaris-topology.yaml - topology configuration
- polaris-health.yaml - Polaris health general parameters
- polaris-pdns.yaml - Polaris PDNS general parameters

Start pdns `/etc/init.d/pdns start`

Use `/opt/polaris/bin/polaris-health [-d] (start|restart|stop)` to control the Polaris health application.
