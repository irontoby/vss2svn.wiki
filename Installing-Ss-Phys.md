**__NOTE__: This wiki page was converted from the [Google Code Repo Wiki]
(https://code.google.com/p/vss2svn/wiki/Welcome). Some formatting may not
have survived, and some links may be broken. See <a href="/irontoby/vss2svn/">
the README page</a> for more info.**

[# Prebuilt Binary

'''NOTE:''' You do __not__ need to build ssphys unless you want to hack on the code, you need features which have been committed but are not yet in a release or nightly build, or you want to run the migration on Linux. Otherwise, simply [wiki:InstallingVss2Svn download the latest release or nightly zipfile]([[Page Outline]]]).


# Building From Source

## Get ssphys Source

 1. Checkout ssphys from pumacode
```
svn checkout http://svn.pumacode.org/repos/vss2svn/trunk/ssphys ssphys
```
 Note: use "checkout" not "export" or the makefile will have dependency problems with version.h.

## Build ssphys Source

### Linux

### = Prerequisites =

 - On Debian-based systems (below is from Ubuntu 8.04) you'll need:
```
sudo apt-get install build-essential g++ libtool automake autoconf libboost-program-options-dev libboost-filesystem-dev libtext-glob-perl libossp-uuid-perl
```
 - On Gentoo, boost can be built and installed with the following command:
```
emerge boost
```
 - '''Warning''' ssphys is not 64-bit safe.  If you build on a 64-bit machine it will fail with "''{{{unrecognized file}}}''".  See this [thread](http://www.mail-archive.com/vss2svn-users@lists.pumacode.org/msg00941.html) and this [thread](http://lists.pumacode.org/pipermail/vss2svn-users-lists.pumacode.org/2007-December/001316.html). One reputed workaround:
   ''...in SSTypes.h, unsigned longs are being used as members in some structs, breaking things, due to the assumption that they'll be 32-bits wide.  I just changed the typedef for "ulong" at the top of the file to be an unsigned int, recompiled, and it worked fine.''

### = Build Steps =

```
cd ssphys
./runauto.sh && ./configure && make
```

### Windows

### = Prerequisites =

 - VS2005 (or VS2005 SP1)
 - boost (>1.33) from www.boost.org
 - SubWCRev.exe from TortoiseSvn (http://tortoisesvn.tigris.org/)

### = Build Steps =

### == Build boost ==

 1. Get Boost from http://www.boost.org/ (boost_1_33_1.zip)
    You also need boost-jam to build (boost-jam-3.1.13-1-ntx86.zip)
    You can get the windows installer, so You wouldn't need to build the boost. 
    (Be sure to get the exact versions. newer ones might give problems while building ssphys.)
    But I am a little bit paranoid about the ability of installers to uninstall,
    so I took the harder way.
 1. Unpack boost. 
 1. Unpack boost-jam into boost directory %PATH% or into the Boost directory.
 1. Open command prompt (cmd.exe) and navigate to the boost directory. Execute
    "bjam -sTOOLS=vc-8_0 stage" to build, if you want to use  VS2005 C++ to 
    build. For other compilers, consult Boost/more/getting_started.html 
    instructions.
 1. Go and grab cup of coffe. Boost build takes quite long time.
 1. Open VS2005 and navigate to "Tools->Options->Projects and Solutions->vc++ Directories"
 1. Add the complete "boost" path of your boost installation to the "Include Files" section
 1. Add the complete "stage\lib" path of your boost installation to the "Library Files" section
### == Build ssphys ==

 1.  Open ssphys.sln in VS2005
 1. In the solution explorer check whether the ssphys project is written in bold (== Startup Project)
 1. Select the "Debug" or "Release" configuration
 1. Build the solution.

If you come across a failure like
```
Performing Custom Build Step on ..\version.in
Der Befehl "SubWCRev" ist entweder falsch geschrieben oderkonnte nicht gefunden werden.
Project : error PRJ0019: A tool returned an error code from "Performing Custom Build Step on ..\version.in"
Build log was saved at "file://f:\src\vss2svn\vss2svn\ssphys\tmp\ssphys\Debug\BuildLog.htm"
ssphys - 1 error(s), 0 warning(s)
```

you probably don't have setup your PATH environment variable to point to the installation of TortoiseSvn's bin directory, or you don't want to do this. Please note also, that you need to restart VS2005 if you have changed the environment while VS2005 was running.

If you don't want to use the SubWCRev function you can do the following:

 1. Navigate to ssphys/version.in in solution explorer, open proeprties and set
    "Exclude from build" to YES
 1. Open explorer and copy that "version.in" to "version.h" in same folder.
 1. Open that file and apply some creativity in changing $xxx$ with appropriate 
    values.

### Mac OSX

See [here](http://attila.tajti.info/compiling-ssphys-on-mac-os-x) for more information on compiling the ssphys tool on Macs, thanks to Attila Tajti for the report and patch.