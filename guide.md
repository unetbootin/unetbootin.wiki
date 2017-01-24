Creating and booting from a [Live USB](http://en.wikipedia.org/wiki/Live_USB) drive can be used as an alternative to the standard approach of burning and booting a Linux CD. This is particularly useful for installing Mint on computers that have trouble booting from CDs, or for those who can't or don't want to burn a CD. 

## Graphical installation using UNetbootin

### Summary

[UNetbootin](http://unetbootin.github.io/) provides a GUI to create Live USB drives from ISO files. To create a Live USB using UNetbootin, download an ISO file, select it under UNetbootin's "diskimage" option, and specify your target USB disk under "Drive:". Note that the USB drive must be formatted as FAT32; otherwise it won't be listed. After pressing OK, wait as the ISO is extracted to your USB drive; once done, you will have a bootable Linux Mint Live USB drive. 

### Downloads

[UNetbootin](http://unetbootin.github.io/) ([Download Windows Version](http://unetbootin.sourceforge.net/unetbootin-windows-latest.exe) or [Download Linux Version](http://unetbootin.sourceforge.net/unetbootin-linux-latest) [Download Mac OS X Version](http://unetbootin.sourceforge.net/unetbootin-mac-latest.zip)) 

### Requirements

1 GB or larger USB drive, formatted as [FAT32](http://en.wikipedia.org/wiki/FAT32) (most USB drives come formatted as FAT32 by default, but if you need to format it, on Windows, go to My Computer-&gt;right click your USB drive-&gt;format, or on Linux, use GParted or another partition manager) 

Supported operating systems: _Windows_ 2000 and above OR a modern _Linux_ distribution. UNetbootin can also be run from Mac OS X, but note that only PCs (not Macs) can boot the resulting live USB drives. 

On _Windows_ XP, you must be logged on as an administrator; on _Windows_ Vista and above, you will be prompted for permissions via UAC. Please see [question #125389](https://answers.edge.launchpad.net/unetbootin/+question/125389). 

Additional dependencies (_Linux Only_): You will need the packages _syslinux_ and _p7zip-full_ installed (no dependencies on Windows) 

### More information

[Instructions for making your live USB persistent](http://unetbootin.sourceforge.net/diskimg/readme.txt)

### Screenshots

UNetbootin running on Linux Mint: 

![Imported from wikispaces](/raw-attachment/wiki/MiscWikiFiles/unetbootin-linux.png)

UNetbootin running on Windows Vista: 

![UNetbootin running on Windows 7](/raw-attachment/wiki/MiscWikiFiles/unetbootin-windows7.png)
