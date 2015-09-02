### Requirements

- PowerDNS Authoritative Server
- memcache
- Python3.4+
- pyyaml
- python3-memcached
- python-daemon-3K

### Installation

Install Python3.4+ and memcache.

### PowerDNS Authoritative Server

PDNS needs to be built with Remote Backend support, example installation from source(requires Boost libs installed):

```shell
PDNS_VERSION=3.4.6
POLARIS_REPO=/home/user/polaris-core

# download and build PDNS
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

# install Polaris-specific PDNS configuration file
cp ${POLARIS_REPO}/config/pdns.conf /usr/local/etc/
```

### Polaris
```
sudo python3 setup.py install
```
This should also install pyyaml, python3-memcached and python-daemon-3K libraries via PIP.

The following directory structure is created:
```
/opt/polaris/
├── bin
│   ├── check-pdns
│   ├── check-polaris-health
│   ├── polaris-health
│   └── polaris-pdns
└── etc
    ├── polaris-health.yaml.dist
    ├── polaris-lb.yaml.dist
    ├── polaris-pdns.yaml.dist
    └── polaris-topology.yaml.dist
```

Copy /opt/polaris/etc/*.dist files into *.yaml or create new.

Setup the GSLB configuration in polaris-lb.yaml

Set path to python3 executable in /usr/local/etc/pdns.conf(taken from polaris-core/config/pdns.conf) `remote-connection-string` parameters

Start pdns `/etc/init.d/pdns start`

Use `/opt/polaris/polaris-health [start|restart|stop]` to control the Polaris health application.
