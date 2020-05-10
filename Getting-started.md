## Prerequisites

We need to install dependencies for ``cython-hidapi``(https://github.com/trezor/cython-hidapi)
before we proceed to install cm-rgb.

##### Ubuntu
```
sudo apt-get install python-dev libusb-1.0-0-dev libudev-dev
```

##### Arch
There is a package available in [AUR](https://www.archlinux.org/packages/community/x86_64/python-hidapi/) which should satisfy the dependency.

_NOTE: Needs testing, please let me know if this works for you_

```
pacaur -S python-hidapi
```

##### Other platforms
It's possible you already have what is necessary to install cm-rgb pip package so give it a try.
If you have any problems regarding hidapi installation check [cython-hidapi](https://github.com/trezor/cython-hidapi), your issue may already have a solution there.

If you still have a problem please create an issue :)


## Installation

##### Installing from PIP

This is pretty straight forward.
```
pip install cm-rgb
```

##### Installing from Git

```
git clone https://github.com/gfduszynski/cm-rgb.git
cd cm-rgb
pip install .
```

## Usage

See wiki page for tips on how to use the cli & monitor.