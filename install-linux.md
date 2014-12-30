# Installation

osquery supports several distributions of Linux.

For each supported distro, we supply vagrant infrastructure for creating native operating system packages.

To create a package (e.g. a deb on Ubuntu or an rpm on CentOS), simply spin up a vagrant instance.

For example:

```
vagrant up ubuntu14
vagrant ssh ubuntu14
```

Supported distributions are:

- ubuntu14
- ubuntu12
- centos

Once you have logged into the vagrant box, run the following to create a package:

```
cd /vagrant
sudo make deps
make
make package
```

## Sub-components
### Kernel instrumentation
osquery's first bit of linux kernel instrumentation consists of camb (pronounce <i>CAM-bee</i>), which is a kernel module that exposes via sysfs some kernel integrity information. It currently lives out-of-tree. The below guide has been tested on 64-bit Ubuntu, but probably works with other distros with minor tweaking.

Build requirements:

1. Linux kernel headers
1. System.map file for a built kernel

Build steps:

1. git clone https://github.com/facebook/osquery.git
1. sudo apt-get install -y linux-headers-$(uname -r)
1. cd kernel/linux
1. sudo make SMAP=/boot/System.map-$(uname -r) KDIR=/lib/modules/$(uname -r)/build

Install steps:

1. sudo insmod camb.ko

# Deployment

If you're interested in using osquery to monitor Linux servers in a production environment, see the [deployment guide](https://github.com/facebook/osquery/wiki/Deployment#linux).