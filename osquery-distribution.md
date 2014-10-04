# OS X

On OS X, the primary supported way to configure osquery's build dependencies is [Homebrew](http://brew.sh/). Unfortunately, it would be unreasonable to expect every OS X user in a large-scale organization to have Homebrew installed. Many developers prefer [MacPorts](https://www.macports.org/), which [doesn't work well with Homebrew](http://superuser.com/questions/181337/is-it-safe-to-install-both-homebrew-and-macports-on-the-same-machine).

The distribution process for OS X has a few top level goals:

- leverage homebrew to install all build dependencies
- distribute all dependencies with a packaged build
- don't conflict with existing package manager installations

## Creating a package for your organization

First, you should have the build working. For documentation on how to build osquery, see the [building the code](https://github.com/facebook/osquery/wiki/building-the-code) guide. Next, you should understand how to create an osqueryd config file. To understand more about configurable options that you can take advantage of, it's worth reading through the [using osqueryd](https://github.com/facebook/osquery/wiki/using-osqueryd) guide.

As described in the [internal deployment guide](https://github.com/facebook/osquery/wiki/internal-deployment-guide), you should have spent some time [using osqueryi](https://github.com/facebook/osquery/wiki/using-osqueryi) and getting familiar with the SQL tables. Once you've identified a set of SQL queries which you'd like to schedule across your infrastructure and created the appropriate osquery config file, the process to package a deployment is easy.

Once you've [built the code](https://github.com/facebook/osquery/wiki/building-the-code), run the following command from the root of the osquery repository:

```
$ ./tools/make_osx_package.sh -c ~/path/to/my/osquery.conf
```

This tool will recursively identify the specific versions of all homebrew dependencies that you used to compile osquery. The dependencies will then get packaged up into an OS X pkg installer, along with a few other things:

- the osquery binaries (osqueryi and osqueryd)
- a [LaunchDaemon](https://github.com/facebook/osquery/blob/master/tools/com.facebook.osqueryd.plist) which will keep osqueryd running
- the osqueryd config file that you specified via the command line

`make_osx_package.sh` uses the homebrew tools on your system to create an exact replica of your installed packages. This way, if you distribute Boost 1.56.0 (and other common C++ libraries) to your entire organization as apart of osquery, one of the following will be true:

- **The user doesn't write C++ on their laptop:** these users should take no notice that you've installed the libraries.
- **The user is a Homebrew user and a C++ developer:** you installed a new version of the "boost" package for them and set it as default. These files will seamlessly work with the user's existing brew environment.
- **The user uses a package manager which is not Homebrew:** the user should not notice that you've installed these files. The core libraries are installed in a directory which isn't used by other package managers (typically `/usr/local/Cellar`).

Being able to make homebrew dependencies completely relocatable allows us to offer both developers and systems administrators a great experience.

Consider the following output from running `make_osx_package.sh`:

```
$ ./tools/make_osx_package.sh -c ~/Desktop/osquery.conf
[+] calculating dependency tree
[+] copying dependencies
    - rocksdb (/usr/local/Cellar/rocksdb/3.5)
    - boost (/usr/local/Cellar/boost/1.56.0)
    - gflags (/usr/local/Cellar/gflags/2.0)
    - glog (/usr/local/Cellar/glog/0.3.3)
    - thrift (/usr/local/Cellar/thrift/0.9.1)
    - lz4 (/usr/local/Cellar/lz4/r116)
    - pkg-config (/usr/local/Cellar/pkg-config/0.28)
    - snappy (/usr/local/Cellar/snappy/1.1.1)
[+] copying osquery binaries
[+] copying osquery configurations
[+] finalizing preinstall and postinstall scripts
[+] creating package
[+] package created at ~/git/osquery/osqueryd.pkg
```

As the output indicates, the completely distributable package is available at `~/git/osquery/osqueryd.pkg`. Load that package into your favorite OS X package distribution system ([JAMF](http://www.jamfsoftware.com/), [Chef](https://www.getchef.com/chef/), etc) and your clients will be running osqueryd after they install the package.

### Additional customization

The `make_osx_package.sh` tool is relatively straightforward. If you want to modify the command-line arguments used to start osquery, simply modify the [LaunchDaemon](https://github.com/facebook/osquery/blob/master/tools/com.facebook.osqueryd.plist) before you run the script.