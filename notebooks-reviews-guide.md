# Notebooks Reviews Guide

## Runtime environment

- If possible, use [Binder](https://mybinder.org) to evaluate the notebooks

### Installing Quarto on Binder

Open a Terminal tab, then run the following Bash commands:

```sh
pushd "$(mktemp -d)"
QUARTO_RELEASE="1.3.361"
INSTALL_DIR="$HOME/opt/quarto"
BIN_DIR="$HOME/.local/bin"
mkdir -p "$INSTALL_DIR" "$BIN_DIR"
wget "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_RELEASE}/quarto-${QUARTO_RELEASE}-linux-amd64.tar.gz"
tar -C "$INSTALL_DIR" -xvzf "quarto-${QUARTO_RELEASE}-linux-amd64.tar.gz"
ln -s "${INSTALL_DIR}/quarto-${QUARTO_RELEASE}/bin/quarto" "${BIN_DIR}/quarto"
which -a quarto
quarto check
popd
```

*Source: adapted from https://quarto.org/docs/download/tarball.html?version=1.3.361&idPrefix=download*