# OS X

On OS X, the primary supported way to configure osquery's build dependencies is [Homebrew](http://brew.sh/). Unfortunately, it would be unreasonable to expect every OS X user in a large-scale organization to have Homebrew installed. Many developers prefer [MacPorts](https://www.macports.org/), which [doesn't work well with Homebrew](http://superuser.com/questions/181337/is-it-safe-to-install-both-homebrew-and-macports-on-the-same-machine).

The distribution process for OS X has a few top level goals:

- leverage homebrew to install all build dependencies
- distribute all dependencies with a packaged build
- don't conflict with existing package manager installations

## Creating a package for your organization

First, you should have the build working. For documentation on how to build osquery, see the [building the code](https://github.com/facebook/osquery/wiki/building-the-code) guide. Next, you should understand how to create an osqueryd config file. To understand more about configurable options that you can take advantage of, it's worth reading through the [using osqueryd](https://github.com/facebook/osquery/wiki/using-osqueryd) guide.
