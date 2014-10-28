The primary way to install osquery on a personal machine is via source.

Simply clone the repo and run the following:

```
make deps
make
sudo make install
```

Once the project is open sourced, the plan is to get osquery into Homebrew so the community can simply run`brew install osquery` to install osquery and `brew update && brew upgrade osquery` to update to the latest stable release.