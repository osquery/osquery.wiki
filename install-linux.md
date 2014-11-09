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

Note: on CentOS you need to install cmake: `sudo yum install cmake`.

# Deployment

If you're interested in using osquery to monitor Linux servers in a production environment, see the [deployment guide](https://github.com/facebook/osquery/wiki/Deployment#linux).