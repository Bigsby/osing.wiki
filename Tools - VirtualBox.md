This is not a *VirtualBox* manual. There is an [online manual](https://www.virtualbox.org/manual/ch08.html) for that purpose.

## 1. Create a Virtual Machine from *.vdi*

To create a Virtual Machine to run in *VirtualBox*, run, in *Bash*:
1. Create the Virtual Machine
   ```bash
   $ vboxmanage createvm --name «vmName» --ostype Other --register
   ```
2. Add a disk controller to the Virtual Machine
   ```bash
   $ vboxmanage storagectl «vmName» --name «controllerName» --add sata --controller IntelAHCI
   ```
3. Attach the *.vdi* file to the controller
   ```bash
   $ vboxmanage storageattach «vmName» --storagectl «controllerName» --port 0 --device 0 --type hdd --medium «vdiFile».vdi
   ```

## 2. Start/Stop a Virtual Machine

1. Start a VM, in *Bash*
   ```bash
   $ vboxmanage startvm «vmName»
   ```
1. Stop a VM, in *Bash*
   ```bash
   $ vboxmanage controlvm «vmName» poweroff
   ```