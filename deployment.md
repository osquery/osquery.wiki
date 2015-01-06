# Important note

Prior to distributing osquery to your infrastructure, please:

* Verify you have a [[working build|building-the-code]]
* Verify you understand your [[configuration options|using-osqueryd]]
* Verify you have a good understanding of [[osqueryi|using-osqueryi]] and the commands and tables available to you

# Linux

Build a a package by following the instructions [[here|install-linux]].

You can now distribute and install the package across your infrastructure. Note that today, although we offer vagrant virtual machines to compile osquery, on older versions of some operating systems, some of our dependencies don't have nice packages in mainline. For development, to get around this, we compile our dependencies from source. We don't offer packages for our dependencies right now (although we're actively working on it) so if you want to distribute osquery on Linux, distributing the binary dependencies is implied. 

# OSX

A high-level overview:

- leverage homebrew to install all build dependencies
- distribute all dependencies with a packaged build
- don't conflict with existing package manager installations

### Creating a package for your organization

Once you've [[built the code|building-the-code]] and [[set up a config|using-osqueryd]], run the following command from the root of the osquery repository:

```
$ ./tools/deployment/make_osx_package.sh -c ~/path/to/my/osquery.conf
```

This tool will build an OSX package with:

- the osqueryi and osqueryd binaries
- the [LaunchDaemon](https://github.com/facebook/osquery/blob/master/tools/deployment/com.facebook.osqueryd.plist) that is responsible for osqueryd
- the osqueryd config file that was specified via the command line

Here is the output from us running `make_osx_package.sh`:

```
$ ./tools/deployment/make_osx_package.sh -c ~/Desktop/osquery.conf
[+] no custom launchd path was defined. using /Users/reed/git/github/osquery/tools/deployment/com.facebook.osqueryd.plist
[+] copying osquery binaries
[+] copying osquery configurations
[+] finalizing preinstall and postinstall scripts
[+] creating package
[+] package created at
[+] package created at ~/git/osquery/osqueryd.pkg
```

As you can see, the distributable package can be found at `~/git/osquery/osqueryd.pkg`.

You can now use your existing package distribution system ([JAMF](http://www.jamfsoftware.com/), [Chef](https://www.getchef.com/chef/), etc) to push this package to your infrastructure.

### Using a custom LaunchDaemon

If you want to modify the command-line arguments used to start osquery, copy and modify the [LaunchDaemon](https://github.com/facebook/osquery/blob/master/tools/com.facebook.osqueryd.plist) which is included with this repository to suit your liking. When you run `make_osx_package.sh`, include a `-l`/`--launchd-path` flag which indicates the path of your new LaunchDaemon. If specified, this will be used instead of the default LaunchDaemon. For example:

```
./tools/deployment/make_osx_package.sh -c /internal/osquery/osquery.conf -l /internal/osquery/com.facebook.osqueryd.plist
```

### Managing the LaunchDaemon via a different mechanism

Perhaps you just want to deploy the osquery binaries via a pkg and you'd like to manage the scheduling of osqueryd via some other mechanism. To do this, when you run `make_osx_package.sh`, include a `-n`/`--no-launchd` flag. This will make the package just lay the binaries down. The LaunchDaemon won't be included and no LaunchDaemon will be unloaded or loaded by the post-install script of the package. For example:

```
./tools/deployment/make_osx_package.sh -n
```