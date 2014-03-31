The "one" device driver (/dev/one) performs the same job as `/dev/zero`, just with one difference: one gets 1's instead of 0's. This driver implementation is very simple, it does not cover concurrent access and other necessary technices to write a robust/reliable device driver. If one tries to use this driver concurrently, a race condition shall arise.

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/cdev.h>
#include <linux/errno.h>
#include <linux/types.h>
#include <linux/device.h>
#include <linux/slab.h>
#include <linux/fs.h>
#include <linux/proc_fs.h>
#include <linux/fcntl.h>
#include <asm/uaccess.h>
```