The `one` device driver (/dev/one) performs the same job as `/dev/zero`, just with one difference: one gets 1's instead of 0's. This driver implementation is very simple, it does not cover concurrent access and other necessary techniques to write a robust/reliable device driver, which also in this case is not necessary.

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

```c
static struct file_operations one_fops = {
        .owner = THIS_MODULE,
        .read = one_read,
        .open = one_open,
        .release = one_release,
};
```

```c
ret = alloc_chrdev_region(&dev, one_minor, NR_DEVS, DEVNAME);
```

```c
one = kmalloc(sizeof(struct one_dev), GFP_KERNEL);
```


```c
one->one_class = class_create(THIS_MODULE, CLASSNAME);

```