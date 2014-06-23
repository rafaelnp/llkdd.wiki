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

Many devices are accessed through the file system, specially char (character) devices. The can be found under the /dev directory.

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