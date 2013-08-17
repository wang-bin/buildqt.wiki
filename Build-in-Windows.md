scripts are in buildqt/windows

Edit the following vars in buildqt/windows/env.bat

    set GNUWIN32_BIN=G:\GNUWin32\bin
    set PERL_BIN=G:\strawberry\perl\bin
    set MINGW_BIN=G:\build\MinGW\bin
    set QTSRCDIR=G:\dev\qt
    set INCLUDE_SSL=
    set LIB_SSL=

`GNUWIN32_BIN` is required to build Qt4 or Qt5 with angle support(angle need win_flex.exe and bison). 

`MINGW_BIN` is required to build mingw gcc version. otherwise, the value has no effect.


in run VS prompt environment

    cd buildqt\windows

to build with msvc 2010(replace 2010 if other version is used, e.g. 2012)

    call env.bat vc 2010

to build with mingw gcc

    call env.bat g++

then 

    configure %QT4OPT%

or for Qt5

    configure %QT5OPT%

after configure done, for VC run

    nmake

or if you have jom, run

    jom

for mingw, run

    mingw32-make


## TODO:

* simplify the commands. for example, only run `qbuild qt4` or `qbuild qt5`, and no manual configure.
* shortcut for each mkspec
* resolve headers
* packing with qt.conf
* detect compiler(arch...), Qt version(for different configure options)
