# Configuring, compiling and installing the Linux kernel

This document's goal is to have in the end, an functional Linux kernel X86_64 architecture on laptops/desktops with a general configuration, that can be improved/refined to a particular laptop/desktop manufacturer/model over the time.

It is assumed the necessary development tools (gcc, make, etc..) are already installed, and that grub2 is used as bootloader. If not, one can take a look at the [references](https://wiki.archlinux.org/index.php/Kernel_Compilation/Alternative_Manual_Method) at the end of this document and find the necessary steps to do it on the mainstream Linux distributions.

## Download the source code

Before starting, create the directory `~/src` with `mkdir ~/src` and change to it with `cd ~/src`.

The Linux kernel source code can be downloaded from here:

```sh
git clone git://git.kernel.org/pub/scm/linux/kernel/git/stable/linux-stable.git
```

or if you are behind a proxy/firewall:
```sh
https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git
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

As a last step, open the `.config` and search for the `CONFIG_LOCALVERSION` and change it for a name you like, so you can easily identify your custom kernel later. Just as an example, I changed to:

```sh
CONFIG_LOCALVERSION="-custom"
```

So your custom kernel version will be: `3.16.4-custom`.

## Compiling

```sh
make LOCALVERSION= all -jX
```
where `X` is the number of cores your processor has multiplied by 2. Using this parameter, the make starts X threads in parallel, thus compiling the Linux kernel faster.

The `LOCALVERSION=` avoids the build system to append a `+` on the kernel version. Take a look at [this](
https://stackoverflow.com/questions/19333918/dont-add-to-linux-kernel-version) for more information.

## Installing

```sh
sudo make modules_install
```

If LVM, encrypted root file system, root file system on a logical partition are not being used, just execute:

```sh
sudo make install
```
It will install the new kernel under `/boot/vmlinuz-3.16.4-custom`.

On the other hand there the option to create a initramfs

The last step is to add the new kernel to the bootloader. Fortunately, the grub2 makes this procedure very simple. Just execute the following command:

```sh
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
or 

```sh
grub2-mkconfig -o /boot/grub2/grub.cfg
```

depending on the distro used, the grub and its config file may have other name. If the last two commands don't work, look your distro's documentation.


## Testing

Now it is time to test your new fresh kernel. Reboot your computer and select your new kernel on the grub2 menu.

## Further Steps

Now you have a custom kernel up and running on your computer. One drawback (as you may have noticed), it takes a long to compile everything, because of hundreds of modules and subsystems you may not need.

```sh
lsmod
```

```sh
lsusb
```

```sh
lspci
```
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

[Initramfs](https://en.wikipedia.org/wiki/Initramfs)
[Dracut](https://dracut.wiki.kernel.org/index.php/Main_Page)
[Initramfs/HOWTO](http://wiki.gentoo.org/wiki/Initramfs/HOWTO)
[Mkinitcpio](https://wiki.archlinux.org/index.php/Initramfs)
[Optimizing Bootup With mkinitcpio](http://blog.falconindy.com/articles/optmizing-bootup-with-mkinitcpio.html)

