### Dependancies.

- PowerDNS Authoritative Server
- memcache
- Python3.4.3+
- pyyaml
- python-memcached
- python-daemon-3K

First, make sure you have Python **3.4.3+** and memcached installed and running.

### Install Python3.

If you don't have the minimum required version of Python3 installed, here is an example procedure of installing it from source to an alternative directory on CentOS 7.

Install system libraries.
```shell
sudo yum -y install openssl-devel readline-devel
```

Download and unpack Python.
```shell
PYTHON_VERSION=3.5.3
INSTALL_PREFIX=/opt/python3

wget https://www.python.org/ftp/python/${PYTHON_VERSION}/Python-${PYTHON_VERSION}.tgz
tar -xvf Python-${PYTHON_VERSION}.tgz
cd Python-${PYTHON_VERSION}
```

Edit Modules/Setup.dist to enable SSL.
```
# Socket module helper for SSL support; you must comment out the other
# socket line above, and possibly edit the SSL variable:
SSL=/usr
_ssl _ssl.c \
    -DUSE_SSL -I$(SSL)/include -I$(SSL)/include/openssl \
    -L$(SSL)/lib64 -lssl -lcrypto
```

Configure, compile and install, `--enable-optimizations` is an optional parameter that, supposedly, makes Python code run 10% faster on average (also greatly increases the time needed to install Python itself).
```shell
./configure --prefix=${INSTALL_PREFIX} --enable-optimizations
make -j 4
sudo make install
```

Add `/opt/python3/bin` to the PATH.

### Install PowerDNS Authoritative Server.

PowerDNS needs to be built with Remote Backend support, example installation from source on CentOS 7.

```shell
# install system libraries
sudo yum -y install gcc-c++ boost boost-devel

PDNS_VERSION=4.0.3

# download and build pdns
wget -P /tmp/ https://downloads.powerdns.com/releases/pdns-${PDNS_VERSION}.tar.bz2
tar -xvf /tmp/pdns-${PDNS_VERSION}.tar.bz2 -C /tmp
cd /tmp/pdns-${PDNS_VERSION}
./configure --with-modules="remote" && make -j 4
sudo make install

# install pdns systemd file
sudo cp pdns/pdns.service.in /etc/systemd/system/multi-user.target.wants/pdns.service

# edit pdns.service and set @sbindir@ to the path to pdns_server binary
# additionally I had to change Type from notify to simple, e.g.:
# [Service]
# Type=simple
# ExecStart=/usr/local/sbin/pdns_server --guardian=no --daemon=no --disable-syslog --write-pid=no

# clean up
sudo rm -rf /tmp/pdns-${PDNS_VERSION}.tar.bz2 /tmp/pdns-${PDNS_VERSION}
```

### Install Polaris GSLB.
```shell
git clone https://github.com/polaris-gslb/polaris-gslb.git
cd polaris-gslb
sudo /path/to/py3/bin/python3 setup.py install
```
This should also install pyyaml, python-memcached and python-daemon-3K libraries via PIP.

The following files are created:
```
/opt/polaris/
├── bin
│   ├── check-pdns
│   ├── polaris-health
│   ├── polaris-health-control
│   ├── polaris-memcache-control
│   ├── polaris-pdns
│   └── polaris-pdns-control
├── etc
│   ├── pdns.conf.dist
│   ├── polaris-health.yaml.dist
│   ├── polaris-lb.yaml.dist
│   ├── polaris-pdns.yaml.dist
│   └── polaris-topology.yaml.dist
└── run

/etc/default/polaris
```

Ensure /etc/default/polaris has a correct PATH to py3 executable, e.g.:
```shell
export PATH=$PATH:/opt/python3/bin
export POLARIS_INSTALL_PREFIX=/opt/polaris
```

Install the Polaris-specific PDNS configuration file
```shell
cp /opt/polaris/etc/pdns.conf.dist /usr/local/etc/pdns.conf
```

Copy /opt/polaris/etc/*.dist files into *.yaml or create new ones and configure:

- polaris-lb.yaml - LB configuration
- polaris-topology.yaml - topology configuration
- polaris-health.yaml - Polaris health general parameters
- polaris-pdns.yaml - Polaris PDNS general parameters

Start pdns `/etc/init.d/pdns start`

Use `/opt/polaris/bin/polaris-health [status|start|start-debug|stop|restart]` to control the Polaris health application.

`/opt/polaris/bin/polaris-memcache-control [get-generic-state|get-ppdns-state|get-heartbeat|check-heartbeat]` can be used to display various memcache values set by Polaris.
* `get-ppdns-state` shows the state table used for query distribution
* `get-generic-state` shows the full health table
