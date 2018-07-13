Converting the build system to scons.

Sources:

* [SConstruct](https://github.com/ali1234/rpi-ramdisk/blob/scons/SConstruct)
* [kernel/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/kernel/SConscript)
* [firmware/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/firmware/SConscript)
* [sysroot/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/sysroot/SConscript)
* [packages/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/SConscript)
* [packages/qt/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/qt/SConscript)
* [packages/qmldemo/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/qmldemo/SConscript)

Status:

* Packages can depend on debs for building.
* Packages can depend on other packages.
* Install to the root filesystem is not done yet.