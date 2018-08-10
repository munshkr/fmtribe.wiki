FMTribe is a 32-bit program, so you will need an DPMI server for running it.

First download the following files and copy them to your DOS drive:
* [unzip32.exe](http://www.delorie.com/pub/djgpp/current/unzip32.exe): to unzip the zip files
* [v2misc/csdpmi7b.zip](http://www.delorie.com/pub/djgpp/current/v2misc/csdpmi7b.zip): CWSDPMI - DPMI server

```
C:\> mkdir djgpp
C:\> cd djgpp
```

Use djgpp's `unzip32.exe` to unzip the DPMI file you downloaded into the `C:\DJGPP` folder.

```
C:\DJGPP> unzip32 d:\tmp\csdpmi7b.zip
```

When properly installed, you should have a `c:\djgpp\bin` directory.
You need to update your `C:\AUTOEXEC.BAT` to include the following lines:

```
set PATH=C:\DJGPP\BIN;%PATH%
```

Note that the PATH statement should follow any other PATH statements, or you
may edit an existing PATH statement.

You'll need to reboot your computer for these changes to take effect. If you
are using a DOS emulator like DOSBox, just restart it.