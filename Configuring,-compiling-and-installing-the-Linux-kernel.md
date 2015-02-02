# Configuring, compiling and installing the Linux kernel

This document's goal is to have in the end, an functional Linux kernel for the X86_64 architecture on laptops/desktops with a general configuration, that can be improved/refined to a particular manufacturer/model over the time.

It is assumed the necessary development tools (gcc, make, etc..) are already installed, and that grub2 is used as bootloader. If not, one can take a look at the [references](https://github.com/rafaelnp/llkdd/wiki/Configuring,-compiling-and-installing-the-Linux-kernel#references) at the end of this document and find the necessary steps to do it on the mainstream Linux distributions.

## Download the source code

Before starting, create the directory `~/src` with `mkdir ~/src` and change to it with `cd ~/src`.

The Linux kernel source code can be downloaded from here:

```sh
git clone git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
```

or if you are behind a proxy/firewall:

```sh
git clone https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git
```

create this symbolic link:

```sh
ln -s linux-stable linux
```

then download the tags (releases):

```sh
cd linux
git pull --tags origin
```
and checkout the version `v3.16.4`

```sh
git checkout v3.16.4
```

The version `v3.17.y` is not used because it caused some issues on some laptops. I myself have an issue with it, and therefore I opened a drm/radeon [bug](https://bugs.freedesktop.org/show_bug.cgi?id=85204) on DRI bugzilla, which I am trying to [bisect](https://www.kernel.org/pub/software/scm/git/docs/git-bisect.html), in order to find the cause. If you search more, other issues related to this version will be found, even in different distros.

## Configuring

Many (or some) distros include their kernel `.config` file in the kernel. It is to copy this information and generate your first `.config` file, so you don't to start from the scratch. Type the following on the terminal:

```sh
zcat /proc/config.gz > .config
```
or if you have and older version:

```sh
cat /proc/config > .config
```

If you couldn't find the `.config` file, your distribution doesn't include it in the kernel. No problem, you can download one from [here](https://raw.githubusercontent.com/rafaelnp/llkdd/master/config-x86_64-3.16.4-generic). This is a generic one for the version 3.16.4, used on the Arch Linux distro.

If it is the more convenient way for you, just download it:

```sh
wget https://raw.githubusercontent.com/rafaelnp/llkdd/master/config-x86_64-3.16.4-generic
cp config-x86_64-3.16.4-generic .config
```

For a initial configuration it is enough, because most almost everything is compiled as modules, so it can be used in as many different pcs/laptops as possible.

**TODO: add make localmodconfig infos**

As a last step, open the `.config` and search for the `CONFIG_LOCALVERSION` and change it for a name you like, so you can easily identify your custom kernel later. Just as an example, I changed to:

```sh
CONFIG_LOCALVERSION="-custom"
```

So your custom kernel version will be: `3.16.4-custom`.

## Compiling

```sh
make LOCALVERSION= all -jX
```
where `X` is the number of processor core times 2. Using this parameter, the make starts X threads in parallel, thus compiling the Linux kernel faster.

The `LOCALVERSION=` avoids the build system to append a `+` on the kernel version. Take a look at [this](
https://stackoverflow.com/questions/19333918/dont-add-to-linux-kernel-version) for more information.

## Installing

When the compilation process is finished, it is time to install the modules (device drivers) on the system:
```sh
sudo make modules_install
```
The files are copied to `/lib/modules/3.16.4-custom`.

The next command does the safe for the kernel:

```sh
sudo make install
```
It will install the new kernel under `/boot/vmlinuz-3.16.4-custom`.

### Optional: initramfs

The initramfs is a in low footprint memory file system, that supports the kernel providing the necessary drivers/infrastructure to mount the root filesystem. It's been proven useful when the system must boot in one of the following situations:

* LVM
* encrypted root file system
* RAID
* root file system on a logical partition
* network boot
* network mounted root file system 

How to create one, depends on the distro used. The main tools currently used by different distros are dracut,initramfs-tools, mkinitcpio. Read your distro's documentation for more information. There are some [references](https://github.com/rafaelnp/llkdd/wiki/Configuring,-compiling-and-installing-the-Linux-kernel#references) in the end of this document as well.

The last step is to add the new kernel to the bootloader. Fortunately, the grub2 bootloader makes this procedure very simple. Just execute the following command:

```sh
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
or 

```sh
grub2-mkconfig -o /boot/grub2/grub.cfg
```

depending on the distro used, the grub and its config file may have other name. If the last two commands don't work, look your distro's documentation.


## Testing

Now it is time to test your new fresh kernel. Reboot your computer and select your new kernel on the grub2 menu. It should work with no issue, since a generic and comprehensive `.config` was used for configuring the custom kernel.

## Further Steps

Now you have a custom kernel up and running on your computer. One drawback (as you may have noticed), it takes a long to compile everything, because of hundreds of modules and subsystems you may not need.
Bellow there are some tools that can help to find the used modules.

The lsmod list all the loaded modules, included the ones that don't interact with the hardware directly,
e.g. usbcore, libata.

```sh
lsmod
```

or running `lspci`:
```sh
lspci -vv | grep driver
	Kernel driver in use: pcieport
	Kernel driver in use: mei_me
	Kernel driver in use: ehci-pci
	Kernel driver in use: snd_hda_intel
	Kernel driver in use: pcieport
	Kernel driver in use: pcieport
	Kernel driver in use: pcieport
	Kernel driver in use: ehci-pci
	Kernel driver in use: lpc_ich
	Kernel driver in use: ahci
	Kernel driver in use: intel ips
	Kernel driver in use: radeon
	Kernel driver in use: snd_hda_intel
	Kernel driver in use: ath9k
	Kernel driver in use: sdhci-pci
	Kernel driver in use: sky2
```

and `lsusb` lists the connected usb devices:

```sh
lsusb                   
Bus 002 Device 002: ID 8087:0020 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 004: ID 0489:e00f Foxconn / Hon Hai Foxconn T77H114 BCM2070 [Single-Chip Bluetooth 2.1 + EDR Adapter]
Bus 001 Device 002: ID 8087:0020 Intel Corp. Integrated Rate Matching Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

Other ways to trim the kernel is, e.g. disable pcmcia if one desktop is used, or disable RAID and its drivers, if your computer doesn't have a RAID. There are some obvious examples as quoted, by in general there is no common "recipe" for this.

## References

The links bellow provide additional information  regarding custom kernel config/comipile/install on the mainstream distros.
 
Arch Linux: [Kernels/Compilation/Traditional](https://wiki.archlinux.org/index.php/Kernel_Compilation/Alternative_Manual_Method)
[base-devel group](https://www.archlinux.org/groups/x86_64/base-devel/)<br>
CentOS: [I Need to Build a Custom Kernel](http://wiki.centos.org/HowTos/Custom_Kernel)<br>
Debian: [Compiling a New Kernel](http://kernel-handbook.alioth.debian.org/)<br>
Fedora: [Building a custom kernel on fedora](http://broken.build/2012/02/12/custom-kernel-on-fedora/)<br>
Suse: [Compiling the Linux Kernel, the SUSE way](https://www.suse.com/communities/conversations/compiling-de-linux-kernel-suse-way/)<br>
Ubuntu: [Kernel/Compile](https://help.ubuntu.com/community/Kernel/Compile)<br>

About initramfs:

[Initramfs](https://en.wikipedia.org/wiki/Initramfs)<br>
[Dracut](https://dracut.wiki.kernel.org/index.php/Main_Page)<br>
[Initramfs/HOWTO](http://wiki.gentoo.org/wiki/Initramfs/HOWTO)<br>
[Mkinitcpio](https://wiki.archlinux.org/index.php/Initramfs)<br>
[Optimizing Bootup With mkinitcpio](http://blog.falconindy.com/articles/optmizing-bootup-with-mkinitcpio.html)<br>

