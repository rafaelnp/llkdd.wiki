Welcome to the LLKDD wiki!

For further information on Linux device drivers/Kernel programming, Hardware, C, git see also the [[References|References]] page.

## 0 Before starting

As the Linux Kernel evolves at a fast pace, some improvements are introduced making previous code obsolete/deprecated. It means, new code should use the new interfaces/methods/APIs. So far these one be listed here:

### 0.1 Semaphores
They were replaced by the new mutex interface, in order to implement concurrency management, when a process/thread can be put to sleep. See: [Documentation/mutex-design.txt](https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/Documentation/mutex
design.txt?id=455c6fdbd219161bd09b1165f11699d6d73de11c)

### 0.2 register-chrdev/unregister-chrdev
This character device (registration) interface was deprecated in favor of [cdev interface](https://lwn.net/Articles/195805/). This interface is used to register a new char device into the Kernel.

### 0.3 Major and minor numbers

Many devices are accessed through the file system, specially char (character) devices. The can be found under the /dev directory. The kernel needs to know how to access the device. Not only does the kernel need to be told what kind of device is being accessed but also any special information, such as the partition number if it is a hard disk or if it is mouse for example. This is accomplished by the major number and minor number of that device. 

The major number is the association between the device driver and the device. All devices controlled by the same device driver have a common major number. The minor number is used to distinguish the different devices on the same controller or class/type and exposes to the kernel some device characteristics, like partition in a hard disk. The example bellow (`ls -l /dev/sd*`) lists the first hard disk partitions:

```sh
brw-rw---- 1 root disk 8, 0 Jun 23 08:30 /dev/sda
brw-rw---- 1 root disk 8, 1 Jun 23 08:30 /dev/sda1
brw-rw---- 1 root disk 8, 2 Jun 23 08:30 /dev/sda2
```

### 0.4 Why does one use `goto` ?

There is a lot of debate and flame wars regarding the `goto` statement use. And a lot of misconception too.
The `goto` is nothing more than a `jmp` (jump not equal), `jne` (jump not equal), `je` (jump equal) instruction in assembly/machine language. Every [high-level programming language](http://en.wikipedia.org/wiki/High-level_programming_language) is translated (interpreted or compiled) to machine/assembly language in order to be executed by the target processor. Therefore it uses the instructions described bellow.

[coding style, chapter 7](https://www.kernel.org/doc/Documentation/CodingStyle)


### 0.5 Why is `C++` not used ?

Already answered by Linus Torvalds and other Kernel Hackers [here](http://www.tux.org/lkml/#s15-3).

## 1 Device Drivers
Right bellow one can find documentation about the device drivers written in this repository.

#### 1.1 [[helloworld|helloworld]]
#### 1.2 [[one|one]]
#### 1.3 [[intn|intn]]
#### 1.4 [[Keyboard logger|kbdlogger]]


### 2 [[Synchronization methods|Synchronization methods]]

TODO: Write this section.

### 3 [[Troubleshooting | Troubleshooting]]

Common problems that may appear during development.