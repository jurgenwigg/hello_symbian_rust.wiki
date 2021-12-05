# Toolchain


**--WIP--** This section is under deep development **--WIP--**

## Requirements


### Software:
1. Belle SDK with offline QtSDK v1.2.1 (which has Anna only by default)
    1. Open C/C++ plugin

    1. offline QtSDK v1.2.1 incl. all Symbian Tools and Anna SDK
    https://katastrophos.net/symbian/mirrors/delight/SDKs/QtSdk-offline-win-x86-v1.2.1.exe
    2.  Belle Qt SDK backup
    https://1drv.ms/u/s!Aq_xrSrIpHH4oXDfwOqxSLzEFsNa?e=8B70Bb
2. GCCE
https://katastrophos.net/symbian/mirrors/delight/Compilers/GCCE%204.6.3/arm-2012.03-42-arm-none-symbianelf-i686-mingw32.tar.bz2
## Tools installation sequence

1. QtSDK v1.2.1 should be installed firstly
```
(default) C:\QtSDK
(mine) D:\QtSDK
```
2. Unpack Belle Qt SDK backup to QtSDK directory
```
(Default) C:\QtSDK\Symbian\SDKs\SymbianSR1Qt474\
(Mine) D:\QtSDK\Symbian\SDKs\SymbianSR1Qt474\
```
3. Set QtSDK as described in [1]. If QtSDK installed in other place you need to change file `D:\QtSDK\Symbian\SDKs\SymbianSR1Qt474\bin` with actual installation path, i.e.
```
[Paths]
Data = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/
Headers = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/include
Binaries = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/bin
Prefix = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/
Demos = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/../../../Demos/4.7
Examples = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/../../../Examples/4.7
Imports = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/epoc32/data/z/resource/qt/imports/
```
and file `D:\QtSDK\Symbian\SDKs\SymbianSR1Qt474\.qmake.cache`:
```
QMAKE_QT_VERSION_OVERRIDE = 4
QT_LFLAGS_SQLITE += -lsqlite3
OBJECTS_DIR     = tmp\\obj\\debug_shared
MOC_DIR         = tmp\\moc\\debug_shared
RCC_DIR         = tmp\\rcc\\debug_shared
sql-drivers    += sqlite
styles         += windows s60
imageformat-plugins += gif tiff jpeg
CONFIG         += minimal-config small-config medium-config large-config full-config system-sqlite build_all debug cross_compile incremental msvc_mp create_prl link_prl depend_includepath QTDIR_build
QT_BUILD_PARTS  = libs tools examples demos
QMAKESPEC       = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/mkspecs/symbian-sbsv2
ARCH            = symbian
QT_BUILD_TREE   = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/
QT_SOURCE_TREE  = D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/
QMAKE_MOC       = $$QT_BUILD_TREE\\bin\\moc.exe
QMAKE_UIC       = $$QT_BUILD_TREE\\bin\\uic.exe
QMAKE_UIC3      = $$QT_BUILD_TREE\\bin\\uic3.exe
QMAKE_RCC       = $$QT_BUILD_TREE\\bin\\rcc.exe
QMAKE_DUMPCPP   = $$QT_BUILD_TREE\\bin\\dumpcpp.exe
QMAKE_INCDIR_QT = $$QT_BUILD_TREE\\include
QMAKE_LIBDIR_QT = $$QT_BUILD_TREE\\lib
```
4. Download and unpack GCCE
https://katastrophos.net/symbian/mirrors/delight/Compilers/GCCE%204.6.3/arm-2012.03-42-arm-none-symbianelf-i686-mingw32.tar.bz2
to chosen directory, mine: `D:\arm-2012.03\`
5. Edit `D:\QtSDK\Symbian\tools\sbs\lib\config\variants.xml` and set paths to proper path of arm GCCE compiler
```
<var name="gcce4_6_3" extends="gcce_base">
    <env name="SBS_GCCE463BIN" type="toolchainpath"/>
    <set name="GCCEBIN" value="$(SBS_GCCE463BIN)"/>
    <set name="GCCECC" value="$(GCCEBIN)/arm-none-symbianelf-g++$(DOTEXE)" type="tool" versioncommand="$(GCCECC) -dumpversion" versionresult="4.6.3"/>
    <set name="RUNTIME_LIBS_LIST" value="drtaeabi.dso dfpaeabi.dso"/>
    <set name="PLATMACROS.VAR" value="GCCE_4 GCCE_4_6"/>
    <set name="ARMMACROS.VAR" value="__GCCE_4__ __GCCE_4_6__"/>
    <set name="LINKER_GROUP_END_OPTION" value="-Wl,--end-group"/>
    <set name="LINKER_GROUP_START_OPTION" value="-Wl,--start-group"/>
    <set name="LINKER_DEFAULT_LIBS" value="-lsupc++ -lgcc -lgcc_eh"/>
</var>
```
6. Check if `%AppData%\Roaming\Nokia\qtversion.xml` and `%AppData%\Roaming\Nokia\toolChains.xml` have proper entries:
```
%AppData%\Roaming\Nokia\qtversion.xml

    <data>
        <variable>QtVersion.1</variable>
        <valuemap type="QVariantMap">
            <value type="int" key="Id">3</value>
            <value type="QString" key="Name">Qt 4.7.4 (SymbianSR1Qt474)</value>
            <value type="QString" key="QMakePath">D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/bin/qmake.exe</value>
            <value type="QString" key="QtVersion.Type">Qt4ProjectManager.QtVersion.Symbian</value>
            <value type="QString" key="SBSv2Directory">D:/QtSDK/Symbian/tools/sbs/bin</value>
            <value type="QString" key="SystemRoot">D:/QtSDK/Symbian/SDKs/SymbianSR1Qt474/</value>
            <value type="bool" key="isAutodetected">false</value>
        </valuemap>
    </data>
---
%AppData%\Roaming\Nokia\toolChains.xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE QtCreatorToolChains>
<!-- Written by Qt Creator 2.4.1, 2021-12-05T16:44:49. -->
<qtcreator>
 <data>
  <variable>ToolChain.0</variable>
  <valuemap type="QVariantMap">
   <value type="QString" key="ProjectExplorer.GccToolChain.Debugger">D:/QtSDK/pythongdb/python_2.7based/gdb-arm-none-symbianelf.exe</value>
   <value type="QString" key="ProjectExplorer.GccToolChain.Path">D:/arm-2012.03/bin/arm-none-symbianelf-gcc.exe</value>
   <valuelist type="QVariantList" key="ProjectExplorer.GccToolChain.SupportedAbis">
    <value type="QString">arm-symbian-device-elf-32bit</value>
   </valuelist>
   <value type="QString" key="ProjectExplorer.GccToolChain.TargetAbi">arm-symbian-device-elf-32bit</value>
   <value type="QString" key="ProjectExplorer.ToolChain.DisplayName">GCCE 4.6.3</value>
   <value type="QString" key="ProjectExplorer.ToolChain.Id">Qt4ProjectManager.ToolChain.GCCE:D:/arm-2012.03/bin/arm-none-symbianelf-gcc.exe.arm-symbian-device-elf-32bit.D:/QtSDK/pythongdb/python_2.7based/gdb-arm-none-symbianelf.exe</value>
  </valuemap>
 </data>
 <data>
  <variable>ToolChain.1</variable>
  <valuemap type="QVariantMap">
   <value type="QString" key="ProjectExplorer.GccToolChain.Debugger">D:/QtSDK/pythongdb/python_2.7based/gdb-arm-none-symbianelf.exe</value>
   <value type="QString" key="ProjectExplorer.GccToolChain.Path">D:/QtSDK/Symbian/tools/gcce4/bin/arm-none-symbianelf-gcc.exe</value>
   <valuelist type="QVariantList" key="ProjectExplorer.GccToolChain.SupportedAbis">
    <value type="QString">arm-symbian-device-elf-32bit</value>
   </valuelist>
   <value type="QString" key="ProjectExplorer.GccToolChain.TargetAbi">arm-symbian-device-elf-32bit</value>
   <value type="QString" key="ProjectExplorer.ToolChain.DisplayName">GCCE</value>
   <value type="QString" key="ProjectExplorer.ToolChain.Id">Qt4ProjectManager.ToolChain.GCCE:D:/QtSDK/Symbian/tools/gcce4/bin/arm-none-symbianelf-gcc.exe.arm-symbian-device-elf-32bit.D:/QtSDK/pythongdb/python_2.7based/gdb-arm-none-symbianelf.exe</value>
  </valuemap>
 </data>
 <data>
  <variable>ToolChain.Count</variable>
  <value type="int">2</value>
 </data>
 <data>
  <variable>Version</variable>
  <value type="int">1</value>
 </data>
</qtcreator>

```

## Sources
[1] N8Delight blog https://n8delight.blogspot.com/2016/01/symbian-development-2016-using-belle.html?m=0