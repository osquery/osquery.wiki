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

## Additional dependencies

`make deps` will take care of installing everything you need to compile osquery
but to properly develop and contribute code, you'll need to install some additional
programs. If you often write C++, you probably already have these programs 
installed. We don't bundle these tools with osquery because many programmers 
are quite fond of their personal installations of LLVM utilities, debuggers, etc.

- clang-format: we use clang-format to format all code in osquery
- valgrind: performance is a top priority for osquery, so all code should be
	thoroughly tested with valgrind
