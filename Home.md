# Build image and SDK

## Preparing

```Shell
cd ~
git clone -b morty git://git.yoctoproject.org/poky.git
git git://git.openembedded.org/meta-openembedded.git
git git://github.com/bonewell/meta-cspp.git
source poky/oe-init-build-env
```
Open `conf/local.conf` and change `DISTRO ?= "poky"` line to `DISTRO ?= "cspp"`

Open `conf/bblayers.conf` and add next lines to `BBLAYERS` variable.
```
/home/<you>/meta-openembedded/meta-oe \
/home/<you>/meta-cspp \
```