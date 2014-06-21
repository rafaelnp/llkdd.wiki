### What is it for ?

The `one` device driver (/dev/one) performs the same job as `/dev/zero`, just with one difference: one gets 1's instead of 0's. 

### Looking at the code

This driver implementation is simple, it does not cover concurrent access and other necessary techniques to write a robust/reliable device driver, which also in this case is not necessary.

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

The driver name, class and number of it are defined here:

```c
#define DEVNAME "one"
#define CLASSNAME "dummy"
#define NR_DEVS 1
```

Global variables for device major and minor numbers:

```c
static int one_major = 0;
static int one_minor = 0;
```

The `struct file_operations` links the I/O communication between the kernel and
user space, using function pointers to implemented functions within the driver. These
same function are named after the system calls. The one driver implements 3 functions:
read, open, release(close).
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

```c
struct one_dev {
	struct cdev one_cdev;
	struct device *one_device;
	struct class *one_class;
};
struct one_dev *one = NULL;
```

The read() file operation, it returns only a "1" character to user space.

```c
ssize_t one_read(struct file *f, char __user *u, size_t size, loff_t *l)
{
	c = 1;

	/* copy the buffer to user space */
	if (copy_to_user(u, &c, 1) != 0)
		return -EFAULT;
	else
		return 1;
}
```

```c
int one_release(struct inode *inode, struct file *filp)
{
	return 0;
}
```


```c
int one_open(struct inode *inode, struct file *filp)
{
	return 0;
}
```


```c
/*
 * Allocated resources cleanup.
 */
void one_cleanup(void)
{
	dev_t dev;
	dev = MKDEV(one_major, one_minor);

	if (&one->one_cdev)
		cdev_del(&one->one_cdev);

	if (one->one_device)
		device_destroy(one->one_class, dev);

	if (one->one_class)
		class_destroy(one->one_class);

	if (one)
		kfree(one);
	unregister_chrdev_region(dev, NR_DEVS);
}
```



Initializes the driver and create the /dev/ and /sys/ files. 

```c
static int __init one_init(void)
{
	int ret = 0;
	int err = 0;
	int devno;
	dev_t dev = 0;

	/* allocates a major and minor dynamically */
	ret = alloc_chrdev_region(&dev, one_minor, NR_DEVS, DEVNAME);
	one_major = MAJOR(dev);

	if (ret < 0) {
		printk(KERN_WARNING "one: can't get major %d\n", one_major);
		return ret;
	}

	printk(KERN_INFO "%s<Major, Minor>: <%d, %d>\n", DEVNAME, MAJOR(dev), MINOR(dev));
	one = kmalloc(sizeof(struct one_dev), GFP_KERNEL);

	if (!one) {
		unregister_chrdev_region(dev, NR_DEVS);
		ret = -ENOMEM;
		return ret;
	}

	memset(one, 0, sizeof(struct one_dev));

	/* creates the device class under /sys */
	one->one_class = class_create(THIS_MODULE, CLASSNAME);

	if (!one->one_class) {
		printk(KERN_ERR " Error creating device class %s", DEVNAME);
		ret = -ENOMEM;
		goto fail;
	}

	/* creates the device class under /dev in cooperation with udev */
	one->one_device = device_create(one->one_class, NULL, dev, NULL, DEVNAME);

	if (!one->one_device) {
		printk(KERN_ERR " Error creating device %s", DEVNAME);
		ret = -ENOMEM;
		goto fail;
	}

	/* char device registration */
	devno = MKDEV(one_major, one_minor);
	cdev_init(&one->one_cdev, &one_fops);
	one->one_cdev.owner = THIS_MODULE;
	one->one_cdev.ops = &one_fops;
	err = cdev_add(&one->one_cdev, devno, NR_DEVS);

	if (err) {
		printk(KERN_NOTICE "Error %d adding /dev/one", err);
		ret = err;
		goto fail;
	}

	return 0;
fail:
	one_cleanup();
	return ret;
}
```

```c
/* dealocate the drivers data and unload it from kernel space memory */
static void __exit one_exit(void)
{
	one_cleanup();
	printk(KERN_INFO "Removing %s driver", DEVNAME);
}
```