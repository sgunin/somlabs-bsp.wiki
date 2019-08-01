Yocto Project based BSP for SoMLabs boards: [http://wiki.somlabs.com/index.php?title=VisionSOM-6ULL](http://wiki.somlabs.com/index.php?title=VisionSOM-6ULL)

SoMLabs BSP is based on FSL Community BSP. See also:
[https://github.com/Freescale/fsl-community-bsp-platform](https://github.com/Freescale/fsl-community-bsp-platform) and [http://freescale.github.io](http://freescale.github.io)

This manual describes how to deploy the image build environment under Ubuntu 16.04.5.

Install necessary packages:
```
$ sudo apt install build-essential git-core libncurses5-dev flex bison texinfo zip unzip zlib1g-dev gettext u-boot-tools g++ xz-utils mtd-utils gawk diffstat gcc-multilib lzop bc chrpath socat libsdl1.2-dev
```
To get the BSP you need to have `repo` installed and use it as:

Install the `repo` utility:

```
$ apt install repo
```
Setup GIT global configs
```
$ git config --global user.email "user@mail"
$ git config --global user.name "User Name"
$ git config --global credential.helper cache
```
Download the BSP source (for example, `thud` revision):

```
$ mkdir somlabs
$ cd somlabs
$ repo init -u https://github.com/sgunin/somlabs-bsp.git -b thud
$ repo sync
```
The `thud` repos is Yocto 2.6.1. Developer manual is available by reference [https://www.yoctoproject.org/docs/?section=developer-manuals](https://www.yoctoproject.org/docs/?section=developer-manuals)

At the end of the commands you have every metadata you need to start work with.

Setup build environment:

```
$ . setup-environment build
```
Build standart SomLabs console image
```
$ bitbake console-image
```
You can also build extended images (from `meta-somlabs-extra` layer):
```
$ bitbake console-extraimage
$ bitbake console-extraimage-debug
```
After the build is finished, you can browse the catalog with the build results
```
$ ls -la ../tmp/deploy/images/visionsom6ull/
```
The directory contains the following files:

_console-image-visionsom6ull.wic.gz_ - symbol link to GZipped SD card image

_somlabs-visionsom-6ul*.dtb_ - symbol links device tree binary compiled files

_u-boot*.imx*_ - symbol links to UBoot binary files

_zImage_ - symbol link to kernel image

The file name includes the build date and time.
For example, the full name of the file to write to the SD card will be `console-image-visionsom6ull-20181220081500.rootfs.wic.gz`.

To write to the SD card, you need to run the following command
```
$ cd ../tmp/deploy/images/visionsom6ull/
$ zcat console-image-visionsom6ull-20181220081500.rootfs.wic.gz | sudo dd of=/dev/sdb bs=1M iflag=fullblock oflag=direct conv=fsync
```
where `/dev/sdb` is the name of the SDCard device in the system (can be obtained using the command lsblk).