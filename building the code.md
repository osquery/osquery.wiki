## Building on OS X

To build osquery on OS X, all you need installed is `pip` and `brew`.
`make deps` will take care of installing the appropriate library
dependencies, but I recommend taking a look at the Makefile, just in case
you see something that might conflict with your personal setup.

Anything that doesn't have a homebrew package is built from source from
https://github.com/osquery/third-party, which is a git submodule of this
repository which is set up by `make deps`.

The complete installation/build steps are as follows:

```
git clone git@github.com:facebook/osquery.git
cd osquery
make deps
sudo make
```

Once the project is built, try running the project's unit tests:

```
sudo make test
```

### A note on automatic developer environment creation

We offer the `make deps` command to make it easier for developers to get going with the osquery project. `make deps` uses homebrew rather extensively on OS X, as well as traditional package managers on various distributions of Linux. If you're trying to run our automatic tool on a machine which is already extremely customized and configured, `make deps` may try to install software which conflicts with software you have installed. If this happens to you, create an issue and/or submit a pull request with a fix. We'd like to support as many operating systems as possible, so if you have regular access to an operating system which the core team doesn't actively support, please consider adding support for your operating system.

## Additional dependencies

`make deps` will take care of installing everything you need to compile osquery
but to properly develop and contribute code, you'll need to install some additional
programs. If you often write C++, you probably already have these programs 
installed. We don't bundle these tools with osquery because many programmers 
are quite fond of their personal installations of LLVM utilities, debuggers, etc.

- clang-format: we use clang-format to format all code in osquery
- valgrind: performance is a top priority for osquery, so all code should be
	thoroughly tested with valgrind
