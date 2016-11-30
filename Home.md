# Build and using image and SDK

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

## Build image
```Shell
bitbake cspp-image-minimal
```

## Build SDK
```Shell
bitbake -c populate_sdk cspp-image-minimal
```

## Using image
The image is to run by QEMU virtualizer.
```Shell
runqemu qemux86
```
The image only contains console interface, in order to login you need to use:

Login: **root**

Password: **root**

In order to shutdown virtual machine you have to run next command on virtual machine:
```Shell
poweroff
```

## Using SDK

In order to install SDK
```Shell
./tmp/deploy/sdk/cspp-glibc-x86_64-cspp-image-minimal-i586-toolchain-2.2.sh
```

In order to use SDK in current console
```Shell
. <path>/<to>/<sdk>/environment-setup-i586-poky-linux
```

Now you can use tools from SDK and build your projects using current console.