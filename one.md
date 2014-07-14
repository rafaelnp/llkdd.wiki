### 1 What is it for ?

The `one` device driver (/dev/one) performs the same job as `/dev/zero`, just with one difference: one gets 1's instead of 0's. 

### 2 Looking at the code

This driver implementation is simple, it does not cover concurrent access and other necessary techniques to write a robust/reliable device driver, which also in this case is not necessary.

#### 2.1 Common code 

Right bellow are the necessary header files for the one driver:

```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/cdev.h>
#include <linux/errno.h>
#include <linux/device.h>
#include <linux/slab.h>
#include <linux/fs.h>
#include <linux/uaccess.h>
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

The `dev_t` is a typedef to a 32-bit unsigned integer, where the first 12 bits represent the major number and the last 20 bits represent the minor number. For the sake of convenience, there is a macro called `MKDEV` that gathers a major and minor and returns a `dev_t`.

```c
 dev_t devnum = MKDEV(major, minor);
```

The `struct file_operations` links the I/O communication between the kernel and
user space, using function pointers to implemented functions within the driver. These
same function are named after the system calls. The one driver implements 3 functions:
read, open, release(close). The line `.owner = THIS_MODULE` tells the kernel the current
driver is "owns" this scruct, in other words, associates the function pointer to the system
calls that have the same names.

```c
static struct file_operations one_fops = {
        .owner = THIS_MODULE,
        .read = one_read,
        .open = one_open,
        .release = one_release,
};
```


For convenience and a good practice as well, the `struct one_dev` is used, so the other structs needed can be found and manipulated easily together:

```c
struct one_dev {
	struct cdev one_cdev;
	struct device *one_device;
	struct class *one_class;
};
struct one_dev *one = NULL;
```

`struct cdev` see: [include/linux/cdev.h:12](https://github.com/torvalds/linux/blob/master/include/linux/cdev.h#L12)

```c
struct cdev {
	struct kobject kobj;
	struct module *owner;
	const struct file_operations *ops;
	struct list_head list;
	dev_t dev;
	unsigned int count;
};
```


`struct device` see:[include/linux/device.h:658](https://github.com/torvalds/linux/blob/master/include/linux/device.h#L658)


`struct class` see: [include/linux/device.h:323](https://github.com/torvalds/linux/blob/master/include/linux/device.h#L323)

These two structs are not copied here because of their size and complexity. For the current driver purpose, they are used to tell the kernel that a new driver must be registered with the sysfs and to create an entry under the `/dev` directory.


#### 2.2 Driver initialization 

We take now a closer look to the `one_init()`function, and explain what it does in more detail. 
We start with the `alloc_chrdev_region` function, responsible for allocating dynamically the major and minor device numbers:

```c
int alloc_chrdev_region(dev_t *dev, unsigned int firstminor, unsigned int count, char *name);
```

|  Parameters  |   type    | Description  |
|--------------|-----------|--------------|
|    *dev      |  output   | holds the frist allocated number (major and minor) |
|  firstminor  |   input   | requested first minor number to use, normally 0 |
|    count     |   input   | the number of minor numbers required |
|    *name     |   input   | associated driver name |
|    int       |  return   | returns 0 on success, negative error code on failure |


`kzalloc`: allocate memory in kernel-space, normally used when the amount of memory is smaller than a page size, and then set it to zero.

```c
void *kzalloc(size_t size, gfp_t flags);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|    size    |   input   | amount of bytes to be allocated |
|    flags   |   input   | specifies the kind of allocation to be done. See table bellow |
|    void *  |  return   | pointer to the allocated memory on success, `NULL` on failure |

The main flags are listed bellow. For complete infos see [include/linux/gfp.h](https://github.com/torvalds/linux/blob/master/include/linux/gfp.h)

| Parameters |  Description  |
|------------|---------------|
|  GFP_USER  | Allocate memory on behalf of user. May sleep |
| GFP_KERNEL | Allocate normal kernel ram. May sleep |
| GFP_ATOMIC | Allocation will not sleep. May use emergency pools. For example, use this inside interrupt handlers |
| GFP_HIGHUSER | Allocate pages from high memory |
|   GFP_NOIO   | Do not do any I/O at all while trying to get memory |
|   GFP_NOFS   | Do not make any filesystem calls while trying to get memory |
|   GFP_NOWAIT | Allocation will not sleep |


`class_create`: create a struct class structure in the sysfs, that can be found in the `/sys/class`directory.

```c
class *class_create(struct module *owner, const char *name);
```

|   Parameters    |   type    | Description  |
|-----------------|-----------|--------------|
|     *owner      |   input   |  pointer to the module that is to “own” this struct class  |
|     *name       |   input   |  pointer to a string for the name of this class  |
| struct class *  |   return  |  pointer to the created class  |


`device_create`: creates a device and registers it with sysfs to the specified class.

```c
struct device *device_create(struct class *class, struct device *parent, dev_t devt, void *drvdata, const char *fmt, ...);
```

| Parameters |   type   | Description  |
|------------|----------|--------------|
|    *cls    |  in/out  | pointer to the associated class struct in sysfs |
|  *parent   |  in/out  | pointer to the parent struct device of this new device, if any |
|    devt    |  in/out  | the dev_t for the char device to be added |
|  *drvdata  |  in/out  | the data to be added to the device for callbacks |
|   *fmt     |  input   | string for the device's name |
|    ...     |  input   |  variable arguments  |
| struct device * |  return  | returns struct device pointer on success, or ERR_PTR on error |


`cdev_init`: Initialize `cdev`, remembering `fops`, making it ready to add to the system with `cdev_add`. 

```c
void cdev_init(struct cdev *cdev, const struct file_operations *fops);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|   *cdev    |  in/out   |  pointer to the struct to be initialized  |
|   *fops    |  input    |  pointer to the file_operations for this device  |


`cdev_add`: add the device to the system, making it live immediately. A negative error code is returned on failure. 

```c
int cdev_add(struct cdev *p, dev_t dev, unsigned count);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|     *p     |   input   | pointer to the `cdev` structure for the device |
|    dev     |   input   | the first device number for which this device is responsible |
|   count    |   input   | the number of consecutive minor numbers corresponding to this device |
|    int     |   return  | Zero on success, a negative error code is returned on failure |


#### 2.3 User-space communication

As we don't need to take care further operations (e.g. concurrency) the `open` and `release` functions, so they just return zero to user-space.  They are executed when the user-space invoke the `open`and `close` system calls respectively.

```c
int one_open(struct inode *inode, struct file *filp)
{
	return 0;
}

int one_release(struct inode *inode, struct file *filp)
{
	return 0;
}
```

`read`: read data from the device.

```c
ssize_t (*read)(struct file *f, char __user *u, size_t size, loff_t *l);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|     *f     |   input   | pointer to the structure that represents the file to be open |
|     *u     |   input   | pointer to the buffer that stores data to be read from the device |
|    size    |   input   | number of bytes to be read |
|     *l     |   input   | pointer to the current reading position/offset |
|   ssize_t  |  return   | a nonnegative return value represents the number of bytes successfully read, on failure a negative error code |

The `one_read` implements this operation, returning only a "1" to user-space. In order to do so, the `copy_to_user`function is used. If an error occurs, an `-EFAULT` is returned to user space.

```c
unsigned long copy_to_user(void __user *to, const void *from, unsigned long count);
```

|   Parameters  |   type    | Description  |
|---------------|-----------|--------------|
|     *to       |   output  | pointer to the buffer in user-space |
|     *from     |   input   | pointer to the buffer holding the data in kernel-space |
|     count     |   input   | number of bytes to be copied to user-space |
| unsigned long |  return   | returns zero on success or non-zero to indicate the number of bytes that weren't transferred |



#### 2.3 Driver cleanup

When device's use is done, its driver should give back the allocated resources before it is removed from kernel-space. This is performed by calling the `one_exit`function:

```c
static void __exit one_exit(void)
{
	one_cleanup();
	printk(KERN_INFO "Removing %s driver", DEVNAME);
}
```

Which calls the `one_cleanup` function, which is also used be the `one_init`function. The used functions are briefly described bellow and should be called in the order they are presented here.


`cdev_del`: remove `cdev` from the system. 

```c
void cdev_del(struct cdev *p);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|     *p     |   input   | pointer to the cdev structure to be removed |


`device_destroy`: remove a previously created device from the system.

```c
void device_destroy(struct class *cls, dev_t devt);	
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|    *cls    |   input   | pointer to the associated device class in sysfs |
|    devt    |   input   | device number (major, minor) to be deallocated |


`class_destroy`: remove a previously created class from sysfs.

```c
void class_destroy(struct class *cls);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|    *cls    |   input   |  pointer to the structure to be deallocated |


`kree`: Free the previously allocated memory with `kmalloc`. If *p is `NULL`, no operation is performed.
Don't free memory not originally allocated by `kmalloc` or you will run into trouble.
 
```c
kfree(const void *p);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|     *p     |   input   | pointer to the address returned by `kmalloc` |


`unregister_chrdev_region`: Return a range of device numbers previously allocated.

```c
void unregister_chrdev_region(dev_t from, unsigned count);
```

| Parameters |   type    | Description  |
|------------|-----------|--------------|
|   from     |   input   | the first in the range of numbers to unregister |
|   count    |   input   | the number of device numbers to unregister |


### 3 Executing the code

Run `make` to compile it. Run `sudo make ins` or `sudo insmod one.ko` to insert the driver in the Linux Kernel memory space. Then take a look at the kernel log and you should see the following line:

```sh
Jun 16 21:09:19 localhost kernel: [41443.956311] one<Major, Minor>: <248, 0>
```

and also run `lsmod` and the output should be like this:

```sh
% lsmod | grep one
one                    12718  0
```

To read from `/dev/one` execute:

```sh
dd if=/dev/one of=one.txt bs=1 count=10
```

Open the `one.txt` file in an editor capable of show the hexadecimal representation and this should be ten 1's:

```
01 01 01 01 01 01 01 01 01 01
``` 

In the end remove the driver from the kernel using:

```sh
sudo rmmod one.ko
```