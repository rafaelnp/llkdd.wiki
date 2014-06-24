### 1 What is it for ?

This driver is an further development from the `one` driver. It implements additionally two features:

* store (write) data provided from user space 
* implements basic concurrency

In other words, the user can set a desired value (integer) and more than one user space programm can read/write in a coherent way. In order to test this driver a user space programm was written additionally, where it can start n threads in parallel (default: 4) that read the driver value, increment it and write it back.


### 2 Looking at the code

As usual the needed headers are listed:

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
#include <asm/uaccess.h>
```


### 3 Executing the code
