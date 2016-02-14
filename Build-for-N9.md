http://qt-project.org/doc/qt-5/configure-options.html

http://qt-project.org/wiki/N9

    ./configure -release -make libs -prefix /opt/dev/qt-qpa-5-harmattan -device linux-harmattan-g++ -device-option CROSS_COMPILE=<sdk_path>/Madde/toolchains/arm-2009q3-67-arm-none-linux-gnueabi-x86_64-unknown-linux-gnu/arm-2009q3-67/bin/arm-none-linux-gnueabi- -sysroot /scratchbox/users/<user>/targets/HARMATTAN_ARMEL

http://qt-project.org/wiki/Category:Devices

http://wiki.maemo.org/Qt5-Maemo5/Development

    configure -release -shared -pch -optimized-qmake -continue -javascript-jit -no-separate-debug-info -silent -accessibility -largefile -developer-build -opensource -nomake examples -nomake tests -confirm-license -device linux-maemo-n9-g++  -device-option CROSS_COMPILE=arm-none-linux-gnueabi-  -sysroot /opt/QtSDK/Madde/sysroots/harmattan_sysroot_10.2011.34-1_slim/  -qt-xcb -make libs


opengl build error:
https://bugreports.qt-project.org/browse/QTBUG-35765

Solution:
include KHR/khrplatform.h in qopengl.h after include <GLES2/gl2.h>

qml link error(also happens in some desktop build. But no if disable icu and enable freetype):

    linking /opt/qt5-n9/qtbase/lib/libQt5Qml.so.5.2.1
    .obj/YarrInterpreter.o: In function `JSC::Yarr::ByteCompiler::compile(WTF::BumpPointerAllocator*)':
    YarrInterpreter.cpp:(.text._ZN3JSC4Yarr12ByteCompiler7compileEPN3WTF20BumpPointerAllocatorE[JSC::Yarr::ByteCompiler::compile(WTF::BumpPointerAllocator*)]+0x470): undefined reference to `JSC::Yarr::newlineCreate()'
    YarrInterpreter.cpp:(.text._ZN3JSC4Yarr12ByteCompiler7compileEPN3WTF20BumpPointerAllocatorE[JSC::Yarr::ByteCompiler::compile(WTF::BumpPointerAllocator*)]+0x4b0): undefined reference to `JSC::Yarr::wordcharCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPattern::spacesCharacterClass()':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr11YarrPattern20spacesCharacterClassEv[JSC::Yarr::YarrPattern::spacesCharacterClass()]+0x20): undefined reference to `JSC::Yarr::spacesCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPatternConstructor::atomBuiltInCharacterClass(JSC::Yarr::BuiltInCharacterClassID, bool)':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomBuiltInCharacterClassENS0_23BuiltInCharacterClassIDEb[JSC::    Yarr::YarrPatternConstructor::atomBuiltInCharacterClass(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x218): undefined reference to `JSC::Yarr::newlineCreate()'
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomBuiltInCharacterClassENS0_23BuiltInCharacterClassIDEb[JSC::Yarr::YarrPatternConstructor::atomBuiltInCharacterClass(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x254): undefined reference to `JSC::Yarr::wordcharCreate()'
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomBuiltInCharacterClassENS0_23BuiltInCharacterClassIDEb[JSC::    Yarr::YarrPatternConstructor::atomBuiltInCharacterClass(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x290): undefined reference to `JSC::Yarr::spacesCreate()'
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomBuiltInCharacterClassENS0_23BuiltInCharacterClassIDEb[JSC::    Yarr::YarrPatternConstructor::atomBuiltInCharacterClass(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x2cc): undefined reference to `JSC::Yarr::digitsCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPattern::wordcharCharacterClass()':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr11YarrPattern22wordcharCharacterClassEv[JSC::Yarr::YarrPattern::wordcharCharacterClass()]+0x24): undefined reference to `JSC::Yarr::wordcharCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPattern::newlineCharacterClass()':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr11YarrPattern21newlineCharacterClassEv[JSC::Yarr::YarrPattern::newlineCharacterClass()]+0x24): undefined reference to `JSC::Yarr::newlineCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPattern::digitsCharacterClass()':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr11YarrPattern20digitsCharacterClassEv[JSC::Yarr::YarrPattern::digitsCharacterClass()]+0x24): undefined reference to `JSC::Yarr::digitsCreate()'
    .obj/YarrPattern.o: In function `JSC::Yarr::YarrPatternConstructor::atomCharacterClassBuiltIn(JSC::Yarr::BuiltInCharacterClassID, bool)':
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomCharacterClassBuiltInENS0_23BuiltInCharacterClassIDEb[JSC::Yarr::YarrPatternConstructor::atomCharacterClassBuiltIn(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x60): undefined reference to `JSC::Yarr::nondigitsCreate()'
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomCharacterClassBuiltInENS0_23BuiltInCharacterClassIDEb[JSC::    Yarr::YarrPatternConstructor::atomCharacterClassBuiltIn(JSC::Yarr::BuiltInCharacterClassID, bool)]+0xac): undefined reference to `JSC::Yarr::nonwordcharCreate()'
    YarrPattern.cpp:(.text._ZN3JSC4Yarr22YarrPatternConstructor25atomCharacterClassBuiltInENS0_23BuiltInCharacterClassIDEb[JSC::    Yarr::YarrPatternConstructor::atomCharacterClassBuiltIn(JSC::Yarr::BuiltInCharacterClassID, bool)]+0x134): undefined reference to `JSC::Yarr::nonspacesCreate()'
    collect2: ld returned 1 exit status

solution:
in `qtdeclarative/src/3rdparty/masm/yarr/YarrPattern.h`, change to
    
    static CharacterClass* newlineCreate() { return 0;}
    static CharacterClass* digitsCreate() {return 0;}
    static CharacterClass* spacesCreate() { return 0;}
    static CharacterClass* wordcharCreate() { return 0;}
    static CharacterClass* nondigitsCreate() { return 0;}
    static CharacterClass* nonspacesCreate() { return 0;}
    static CharacterClass* nonwordcharCreate() { return 0;}


qtmm:

    .moc/moc_qgraphicsvideoitem.cpp: In static member function 'static void QGraphicsVideoItem::qt_static_metacall(QObject*, QMetaObject::Call, int, void**)':
    .moc/moc_qgraphicsvideoitem.cpp:106: error: invalid use of incomplete type 'struct QGraphicsVideoItemPrivate'
    .moc/../../../../../qt-everywhere-opensource-src-5.2.1/qtmultimedia/src/multimediawidgets/qgraphicsvideoitem.h:57: error: forward declaration of 'struct QGraphicsVideoItemPrivate'
    .moc/moc_qgraphicsvideoitem.cpp:107: error: invalid use of incomplete type 'struct QGraphicsVideoItemPrivate'
    .moc/../../../../../qt-everywhere-opensource-src-5.2.1/qtmultimedia/src/multimediawidgets/qgraphicsvideoitem.h:57: error: forward declaration of 'struct QGraphicsVideoItemPrivate'
    .moc/moc_qgraphicsvideoitem.cpp:108: error: invalid use of incomplete type 'struct QGraphicsVideoItemPrivate'
    .moc/../../../../../qt-everywhere-opensource-src-5.2.1/qtmultimedia/src/multimediawidgets/qgraphicsvideoitem.h:57: error: forward declaration of 'struct QGraphicsVideoItemPrivate'

#### alternative libs
header is missing. need freetype 2.4.3
 libfontconfig.so.1.4.4 OpenVG 1.1

    configure -release -shared -pch -optimized-qmake -continue -javascript-jit -no-separate-debug-info -silent -accessibility -largefile -developer-build -opensource -nomake examples -nomake tests -confirm-license -device linux-maemo-n9-g++  -device-option CROSS_COMPILE=arm-none-linux-gnueabi-  -sysroot /opt/QtSDK/Madde/sysroots/harmattan_sysroot_10.2011.34-1_slim/  -qt-xcb -make libs -prefix /opt/qt5-meego -system-freetype  -fontconfig -no-icu

### Problems:
rpath, install, prefix

    qmake -set QT_SYSROOT_USER xxx

qconfig.pri: use QT_SYSROOT_USER instead



### Qt5.3.1

0. qmutex_linux.cpp link error

    `#ifdef QT_LINUX_FUTEX`


1. dbus link error:

remove qdbusmarshaller.cpp in dbus.pro. already included in qdbusargument.cpp

configure:

    configure -release -shared -pch -optimized-qmake -continue -no-separate-debug-info -accessibility -largefile -developer-build -opensource -nomake examples -nomake tests -confirm-license -device linux-maemo-n9-g++  -device-option CROSS_COMPILE=arm-none-linux-gnueabi-  -sysroot /opt/QtSDK/Madde/sysroots/harmattan_sysroot_10.2011.34-1_slim/  -qt-xcb -make libs -prefix /opt/qt531-meego -system-freetype  -fontconfig -no-icu -skip qtwebkit -skip qtxmlpatterns -skip qtscript -system-libpng -system-pcre


opengl error: 
    
    Warning: QXcbIntegration: Cannot create platform OpenGL context, neither GLX nor EGL are enabled
    Fatal: Failed to create OpenGL context for format QSurfaceFormat(version 2.0, options QFlags(), depthBufferSize 24, redBufferSize -1, greenBufferSize -1, blueBufferSize -1, alphaBufferSize -1, stencilBufferSize 8, samples -1, swapBehavior 2, swapInterval 1, profile  0) 

scratchbox: apt-get install libxcb-atom libxcb-event libxcb-icccm libxcb-image libxcb-keysyms libxcb-property libxcb-sync libxcb-xfixes

not scratchbox: to http://mirror.thecust.net/harmattan-dev.nokia.com/pool/harmattan/free/x/xcb-util/ download package（
You need to download the dependent packages）

cd QT_SOURCE_DIR/qtbase/config.tests/qpa/xcb-glx, add "DEFINES += SUPPORT_X11" to xcb-glx.pro

cd QT_SOURCE_DIR/qtbase

exec configure (Do not add "-qt-xcb"), View output：

XCB .................. yes (system library)

      EGL on X ........... yes //The result is yes to solve the problem
      GLX ................ yes
      MIT-SHM ............ yes
      Xcb-Xlib ........... yes
      Xcursor ............ yes (loaded at runtime)
      Xfixes ............. yes (loaded at runtime)
      Xi ................. yes (loaded at runtime)
      Xi2 ................ no
      Xinerama ........... yes (loaded at runtime)
      Xrandr ............. yes (loaded at runtime)
      Xrender ............ yes
      XKB ................ no
      XShape ............. yes
      XSync .............. yes
      XVideo ............. yes

