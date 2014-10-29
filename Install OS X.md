# Installation

Clone the repo:

```
git clone https://github.com/facebook/osquery.git
```

Run the following:

```
make deps
make
sudo make install
```

Note: Once the project is open sourced, we plan to get osquery into Homebrew so the community can run `brew install osquery`, `brew update`, and `brew upgrade osquery`.

# Deployment

To deploy osquery on your OSX machines, see [osquery-distribution](https://github.com/facebook/osquery/wiki/osquery-distribution)