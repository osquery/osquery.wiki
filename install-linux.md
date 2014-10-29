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
sudo su
cd /vagrant
./tools/provision.sh
make
make package
```

# Deployment

Use your existing package deployment procedures to push the package