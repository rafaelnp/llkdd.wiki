# Configuring, compiling and installing the Linux kernel

This document's goal is to have in the end, an functional Linux kernel X86_64 architecture on laptops/desktops with a general configuration, that can be improved/refined to a particular laptop/desktop manufacturer/model over the time.

It is assumed the necessary development tools (gcc, make, etc..) are already installed. If not, one can take a look at the [references](https://wiki.archlinux.org/index.php/Kernel_Compilation/Alternative_Manual_Method) at the end of this document and find the necessary steps to do it on the mainstream Linux distributions.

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
git push --tags origin
```
and checkout the version `v3.16.7`

```sh
git checkout v3.16.7
```

The version `v3.17.3` is not used because it brought some issues on some laptops. I myself have an issue with it, and therefore I opened a drm/radeon [bug](https://bugs.freedesktop.org/show_bug.cgi?id=85204) on DRI bugzilla, which I am trying to [bisect](https://www.kernel.org/pub/software/scm/git/docs/git-bisect.html), in order to find the cause.


## Configuring

```sh
zcat /proc/config.gz > .config
```

```sh
cat /proc/config > .config
```
## Compiling

## Installing

## Testing

## References

Arch Linux:
[Kernels/Compilation/Traditional](https://wiki.archlinux.org/index.php/Kernel_Compilation/Alternative_Manual_Method)
[base-devel group](https://www.archlinux.org/groups/x86_64/base-devel/)
<br>
Debian:<br>
Fedora:<br>
Suse:<br>
Ubuntu:<br>