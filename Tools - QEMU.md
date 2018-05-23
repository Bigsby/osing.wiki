This is not a *QEMU* manual. There is:
- [*QEMU* systems online manual](https://qemu.weilnetz.de/doc/qemu-doc.html) 
- [*QEMU* monitor online manual](https://en.wikibooks.org/wiki/QEMU/Monitor) 

The purpose of this page is only to explain *QEMU* usage in this story.

## 1. Running a boot sector

```bash
$ qemu-system-x86_64 -curses -drive file=«binaryFileName»
```
or 
```bash
$ qemu-system-i386 -curses -drive file=«binaryFileName»
```
Where:
- *-curses* - Makes the emulator run on the current control. Without it a new windows will the emulator will open.
- *-drive* - Defines an new drive for the machine to be created
- *-drive file=«binaryFileName»* - Defines the binary file to be used as the drives storage source.

At this moment, I can't tell the difference between using x86_64 and i386. If/when I find one, I'll share.

## 2. Monitoring machine
To go to *QEMU* monitor press *Esc*+*2* and you'll get something like this:
```
compat_monitor0 console
QEMU 2.5.0 monitor - type 'help' for more information
(qemu) _
```
with a blinking cursor for you to input commands

### 2.1 Check Memory Content
In *QEMU* monitor prompt:
```
(qemu) xp /256hx 0x7c00
```
Where:
- *0x7c00* is the address of memory to start reading from
- *256* is the count/number of results to the output, from the addres onwards
- *h* the size of the results to output
    - *b* - 8 bits
    - *h* - 16 bits
    - *w* - 32 bits
    - *g* - 64 bits
- *x* is the format of the result:
    - *x* - for hexadecimal
    - *d* - for decimal
    - *c* - for characters (in the ASCII table, where available)
    - ... see online manual for more

## 3. Create *VirtualBox* *.vdi*

```bash
$ qemu-img convert -f raw -O vdi «binaryFileName» «outputFileName»[.vdi]

```