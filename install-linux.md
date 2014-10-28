# Installation

osquery supports several distributions of Linux.

For each supported distro, we supply vagrant infrastructure for creating native operating system packages.

To create a package (e.g. a deb on Ubuntu or an rpm on CentOS), simply turn on a vagrant instance.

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
sudo su
cd /vagrant
./tools/provision.sh
make
make package
```

# Deployment

You have a package, now just follow your existing package deployment practices