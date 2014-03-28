As the name says, this driver just "prints" (sends to syslog) a "hello, world" message. This a very simple piece of code that shows the very basic of the Linux device drivers development. First we include the necessary header files:

```c
#include <linux/init.h>
#include <linux/module.h>
```

The next spet is to include the driver entry and exit point to the Kernel:

```c
static int hello_init(void)
{
        printk(KERN_ALERT "Hello, world\n");
        return 0;
}

static void hello_exit(void)
{
        printk(KERN_ALERT "Goodbye, cruel world\n");
}
```

As we can see we use the `printk` function to print the `hello,  world` message. This funcion can be found in the file `include/linux/printk.h` and `kernel/printk.c`.

And in order to tell the Kernel the device driver's entry and exit point, we use the following macros:

```c
module_init(hello_init);
module_exit(hello_exit);
```

And their corresponding declaration and implementation can be found at `include/linux/module.h` and `kernel/module.c`.