# Important note

Prior to distributing osquery to your infrastructure, please:

* Verify you have a [working build](https://github.com/facebook/osquery/wiki/building-the-code)
* Verify you understand your [configuration options](https://github.com/facebook/osquery/wiki/using-osqueryd)
* Verify you have a good understanding of [osqueryi](https://github.com/facebook/osquery/wiki/using-osqueryi) and the commands and tables available to you

# Linux

Build a a package by following the instructions [here](https://github.com/facebook/osquery/wiki/install-linux)

You can now distribute and install the package across your infrastructure

# OSX

A high-level overview:

- leverage homebrew to install all build dependencies
- distribute all dependencies with a packaged build
- don't conflict with existing package manager installations

### Creating a package for your organization

Once you've [built the code](https://github.com/facebook/osquery/wiki/building-the-code), run the following command from the root of the osquery repository:

```
$ ./tools/make_osx_package.sh -c ~/path/to/my/osquery.conf
```

This tool will recursively identify the specific versions of homebrew dependencies you used to compile osquery. The dependencies will be packaged into an OS X pkg installer, along with:

- the osqueryi and osqueryd binaries
- the [LaunchDaemon](https://github.com/facebook/osquery/blob/master/tools/com.facebook.osqueryd.plist) that is responsible for osqueryd
- the osqueryd config file that was specified via the command line

`make_osx_package.sh` uses homebrew on your system to create an exact replica of your installed packages. This way, if you distribute Boost 1.56.0 (and other common C++ libraries) to your entire organization as apart of osquery, one of the following will be true:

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