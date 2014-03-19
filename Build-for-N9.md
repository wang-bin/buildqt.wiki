http://qt-project.org/doc/qt-5/configure-options.html

http://qt-project.org/wiki/N9

    ./configure -release -make libs -prefix /opt/dev/qt-qpa-5-harmattan -device linux-harmattan-g++ -device-option CROSS_COMPILE=<sdk_path>/Madde/toolchains/arm-2009q3-67-arm-none-linux-gnueabi-x86_64-unknown-linux-gnu/arm-2009q3-67/bin/arm-none-linux-gnueabi- -sysroot /scratchbox/users/<user>/targets/HARMATTAN_ARMEL

http://qt-project.org/wiki/Category:Devices

http://wiki.maemo.org/Qt5-Maemo5/Development

    configure -release -shared -pch -optimized-qmake -continue -javascript-jit -no-separate-debug-info -silent -accessibility -largefile -developer-build -opensource -nomake examples -nomake tests -confirm-license -device linux-maemo-n9-g++  -device-option CROSS_COMPILE=arm-none-linux-gnueabi-  -sysroot /opt/QtSDK/Madde/sysroots/harmattan_sysroot_10.2011.34-1_slim/  -qt-xcb -make libs


Build error:
https://bugreports.qt-project.org/browse/QTBUG-35765
Solution:
include KHR/khrplatform.h in qopengl.h after include <GLES2/gl2.h>
