This is not a *QEMU* manual. There is an [online manual](https://qemu.weilnetz.de/doc/qemu-doc.html) for that purpose.

The purpose of this page is only to explain *QEMU* usage in this story.

## 1. Running a boot sector

```bash
$ qemu-system-x86_64 -curses -drive file=«binaryFileName»
```
or 
```bash
$ qemu-system-i386 -curses -drive file=«binaryFileName»
```

> *-curses* - Makes the emulator run on the current control. Without it a new windows will the emulator will open.

> *-drive* - Defines an new drive for the machine to be created

> *-drive file=«binaryFileName»* - Defines the binary file to be used as the drives storage source.

At this moment, I can't tell the difference between using x86_64 and i386. If/when I find one, I'll share.

## 2. Create *VirtualBox* *.vdi*

```bash
$ qemu-img convert -f raw -O vdi «binaryFileName» «outputFileName»[.vdi]

```