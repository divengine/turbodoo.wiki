# Installation

Turbodoo runs on Linux and Windows, in any terminal (also over SSH and inside tmux), or in a web browser on the same machine (see [[Web Mode]]). Linux and Windows are the supported platforms: CI tests every change on both, and the releases are built for both. macOS is not tested on every change; its tests and binaries are run only by hand.

## Ready to run: the release files

Each [release](https://github.com/divengine/turbodoo/releases) has a standalone `turbodoo` binary, with nothing else to install, for:

- **Linux** (x86_64, arm64): the binary alone, a `.tar.gz`, an AppImage, and `.deb`, `.rpm`, `.apk` and Arch packages (`sudo apt install ./turbodoo_*.deb`, `sudo dnf install ./turbodoo-*.rpm`...);
- **Windows** (x86_64): a `.zip` with `turbodoo.exe`, or the `.msi` installer, which puts it on the `PATH`.

`SHA256SUMS` has the checksum of every file. The binaries are not signed yet: Windows SmartScreen asks before the first run. Releases up to 0.1.0 also had macOS archives.

The binary carries the debugger (debugpy) and the web mode (`turbodoo --web`). Python intelligence needs the language server, basedpyright, which the binary does not carry: install it where Turbodoo finds it, in the Python you develop with or on the `PATH`:

```sh
pip install basedpyright          # in your Odoo virtual environment, or
pipx install basedpyright         # on the PATH
```

## As a Python package

Turbodoo needs Python 3.11 or later. It is not on PyPI yet: install it from the repository, or from the
wheel of a release. The `[python]` extra brings basedpyright and debugpy:

```sh
uv tool install 'turbodoo[python] @ git+https://github.com/divengine/turbodoo@v0.3.1'
pipx install 'turbodoo[python] @ https://github.com/divengine/turbodoo/releases/download/v0.3.1/turbodoo-0.3.0-py3-none-any.whl'
```

From a clone of the repository:

```sh
git clone https://github.com/divengine/turbodoo
cd turbodoo
tools/install.sh                          # .venv with turbodoo[python], linked as ~/.local/bin/turbodoo
```

`tools/install.sh` installs the checkout in editable mode: `git pull` is the update. The `[keyring]` extra (`turbodoo[python,keyring]`) adds the operating system's secure store for connection secrets.

## Check it

```sh
turbodoo --version
turbodoo about
```

Then see [[Getting Started]].
