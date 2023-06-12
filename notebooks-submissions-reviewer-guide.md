# Notebooks Submissions Reviewer Guide

## Runtime environment

- If possible, use [Binder](https://mybinder.org) to evaluate the notebooks

### Installing Quarto on Binder

Open a Terminal tab, then run the following Bash commands:

```sh
cd /tmp
QUARTO_RELEASE="1.3.361"
BIN_DIR="$HOME/.local/bin"
wget "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_RELEASE}/quarto-${QUARTO_RELEASE}-linux-amd64.tar.gz"
tar -xvzf "quarto-${QUARTO_RELEASE}-linux-amd64.tar.gz"
mkdir -p "${BIN_DIR}"
ln -s "quarto-${QUARTO_RELEASE}/bin/quarto" "${BIN_DIR}/quarto"
which -a quarto
quarto check
```

*Source: adapted from https://quarto.org/docs/download/tarball.html?version=1.3.361&idPrefix=download*