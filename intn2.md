### 1 What is it for ?

The `intn2` device driver extends the `intn` allowing the user to pass a command line parameter in its initialization, a common operation in Linux Device Drivers. It can be easily show here with the drm driver:

```sh
% modinfo drm    
filename:       /lib/modules/3.13.0-43-generic/kernel/drivers/gpu/drm/drm.ko
license:        GPL and additional rights
description:    DRM shared core routines
author:         Gareth Hughes, Leif Delgass, José Fonseca, Jon Smirl
srcversion:     A1083E2A160BD4F1BEE400E
depends:        
intree:         Y
vermagic:       3.13.0-43-generic SMP mod_unload modversions 
signer:         Magrathea: Glacier signing key
sig_key:        55:AB:2F:E2:8E:D5:C6:0D:F9:58:71:50:D1:73:4C:92:0E:A7:B8:18
sig_hashalgo:   sha512
parm:           edid_fixup:Minimum number of valid EDID header bytes (0-8, default 6) (int)
parm:           debug:Enable debug output (int)
parm:           rnodes:Enable experimental render nodes API (int)
parm:           vblankoffdelay:Delay until vblank irq auto-disable [msecs] (int)
parm:           timestamp_precision_usec:Max. error on timestamps [usecs] (int)
parm:           timestamp_monotonic:Use monotonic timestamps (int)
```

### 2 Looking at the code

#### 2.1 Common code



### 3 Executing the code
