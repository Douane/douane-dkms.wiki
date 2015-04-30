# Douane DKMS module compilation tips

## Enable debug

The kernel module as a debug mode where the amount of logs increases a lot. You can enable it by setting the flag `DEBUG` at compilation time.

You can also edit the Makefile and comment/uncomment the following lines:

```Makefile
# Compilation flags
# EXTRA_CFLAGS=-g -DDOUANE_VERSION=\"$(MODULE_VERSION)\"
# Compilation flags with debug
EXTRA_CFLAGS=-g -DDOUANE_VERSION=\"$(MODULE_VERSION)\" -DDEBUG
```

Now you can run the `make dkms` and it will compile in debug mode.

### Check if debug mode is working

You can check by tailing the kernel log file and see if the __Initializing module__ line appear:

```
Apr 30 05:56:39 osboxes kernel: [ 1747.784747] douane:1131:initialize_module: Initializing module
Apr 30 05:56:39 osboxes kernel: [ 1747.784775] douane:1147:initialize_module: Kernel module is ready!
```

## Re-compile the kernel module

In the case you already have compile the kernel module and you type `make dkms` you will have the following error:

```
# make dkms
Installing Douane Linux kernel module version 0.8.2...
mkdir: cannot create directory ‘/usr/src/douane-0.8.2’: File exists
Makefile:77: recipe for target 'dkms' failed
make: *** [dkms] Error 1
```

You have to use the `rebuilddkms` Makefile custom action.
```