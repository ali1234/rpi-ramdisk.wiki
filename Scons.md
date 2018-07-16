Converting the build system to scons.

Sources:

* [SConstruct](https://github.com/ali1234/rpi-ramdisk/blob/scons/SConstruct)
* [kernel/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/kernel/SConscript)
* [firmware/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/firmware/SConscript)
* [sysroot/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/sysroot/SConscript)
* [packages/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/SConscript)
* [packages/qt/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/qt/SConscript)
* [packages/qmldemo/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/qmldemo/SConscript)
* [packages/qmlrss/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/qmlrss/SConscript)
* [raspbian/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/raspbian/SConscript) (This is the big one)

Status:

* Everything is built
* Some dependencies aren't working right but the first build should work

TODO:

* [packages/gstreamer/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/gstreamer/SConscript)
* [packages/pymtpd/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/pymtpd/SConscript)
* [packages/piratepython/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/piratepython/SConscript)
* [packages/apds9960d/SConscript](https://github.com/ali1234/rpi-ramdisk/blob/scons/packages/apds9960d/SConscript)