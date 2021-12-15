## Flashing the ISO

To begin the installation, the user must first flash the Arch ISO onto a bootable USB. To do this, you must first download the ISO from [here](https://archlinux.org/download/).

> It is recommended that you install the HTTP Direct Downloads instead of their _recommended_ BitTorrent files.

Now all you need is a software to help you flash the ISO onto the USB, like [Rufus](https://rufus.ie/).

> I tried using BalenaEtcher, but it broke my USB by splitting it into two partitions. I highly recommend **against** using it.

If you are using Rufus, you should first check whether your BIOS mode is **UEFI** or **Legacy** by looking at your system information in Windows.

> If you are like me, who has  a UEFI motherboard, but for some reason, use a _Legacy_ BIOS mode, you can switch over to using a _UEFI_ BIOS mode by configuring it in your UEFI menu. If you do not have a UEFI motherboard, this documentation is not for you.

On Rufus, the only setting you need to change from default is the **Partition Scheme**, where it should be set to **GPT**.

## Converting from MBR to GPT

If your drives are already GPT and **have** a EFI partition, you may ignore this section.

>If your drives are MBR, prepare for hell. I went through this.

To check whether your drives are GPT, you can check by using the command prompt terminal on Windows and type in the following commands.

```powershell
# Run cmd.exe as administrator if you have any errors
diskpart
list disk
```

### Using `MBR2GPT`

If under the GPT section, your disk has a **asterisk**, your drive is GPT, if not, it is a MBR disk. If your the **drive where your OS is installed** in is MBR. You may convert it to GPT by typing the following commands in the terminal.

```powershell
# Checks whether your disk can be converted to GPT
mbr2gpt /validate /disk:<your-disk-number> /allowFullOS
```

You can retrieve _your-disk-number_ from the earlier `list disk` command you used in `diskpart`. If you receive no errors from runnning that command, you can boot into Windows Preinstallation Environment (PE) and use the command prompt to run the following command. You can look at this [guide](https://docs.microsoft.com/en-us/windows/deployment/mbr-to-gpt) for more info.

```powershell
mbr2gpt /convert /disk:<your-disk-number>
```

> If you could use the `mbr2gpt` command, then good for you because I could not. This was because the MBR drive which my OS was located, had **no** partitions. If you are like me, I am sorry.

### Using `sgdisk`

If you get errors upon errors, it means you are _special_, congratulations! First, look at your disk manager, if you have no partitions in your OS drive, it means you played around with it before and now have a non-default boot disk setup. You now have two choice:

- Pussy out and reinstall your Windows (EASY)
- Fix this the chad way (RISKY)

If you have chosen the chad way, boot into your Arch ISO from your USB and run the following commands in the shell.

```bash
# List all the existing disks in your computer
$ lsblk

# Converts your MBR disk to GPT (can cause boot problems)
$ sgdisk -g /dev/type-your-drive-here
```

You can find your drive name by using the `lsblk` command and  perform a educated guess to identify which is your drive.

> e.g. `sgdisk -g /dev/nvme0n1`

You can skip this step if your drive is already GPT, but **do not** have a EFI partition.

### Recreating the EFI Partition

 Open up your command prompt, whether in Windows or Windows PE (if you cannot boot back into your Windows) and run the following commands.

```powershell
# Enter the Disk and Partition management tool
$ diskpart

# List all the existing disks in your computer
$ list disk

# Select the disk where you want your EFI partition
$ sel disk type-your-disk-number

# List all the exisiting partitions in your selected disk
$ list partition
```

Now you have to create some free space for your EFI and Microsoft System Reserved (MSR) partition. According to [Arch's recommendations](https://wiki.archlinux.org/index.php/EFI_system_partition) and [external sources](http://woshub.com/how-to-repair-deleted-efi-partition-in-windows-7/):

- EFI Partition: 260MB (SAFE?) or 512MB (SAFE)
- MSR Partition: 16MB

You can choose to shrink or delete an exiting partition to create the necessary space with the following commands.

> I used 512 MB for my EFI partition, just in case.

```powershell
# Selects your partition
$ sel partition type-your-partition-number

# Delete the partition
$ delete partition override

# OR

# Shrink the partition so that there will be 528MB of free space
$ shrink desired=528  
```

If you already have free space, you can simply go to this step and create a EFI and MSR partition.

```powershell
# Select the disk where you want your EFI partition
$ sel disk type-your-disk-number

# Create the EFI partition
$ create partition efi size=512

# List all the exisiting partitions in your selected disk
$ list partition

# Select the EFI partition
$ sel partition type-your-partition-number

# Format the partition
$ format quick fs=fat32 label="whatever-name-you-want"

# Assign a unused letter
$ assign letter=whatever-letter-that-is-unused

# Create the MSR partition
$ create partition msr size=16

# List all the existing volumes in your computer
$ list vol

# Select volume where your Windows resides
$ sel vol type-your-volume-number

# Assign volume with the same letter for your Windows
$ assign letter=letter-your-win10-uses

# Leave the tool
$ exit
```

Now we have to repair the EFI bootloader and the Windows BCD with the following commands.
> The letter of my EFI volume and Windows was S: and C:, respectively. This will be used in our examples hereafter.

```powershell
# Make a directory for the boot files
$ mkdir S:\EFI\Microsoft\Boot

# Copy over the bootfiles into your EFI partition
$ xcopy /s C:\Windows\Boot\EFI\*.* S:\EFI\Microsoft\Boot

# Rebuild the Window BCD (You can replace "Win10" with any other)
$ C:
$ cd EFI\Microsoft\Boot
$ bcdedit /createstore BCD
$ bcdedit /store BCD  /create {bootmgr} /d “Windows Boot Manager”
$ bcdedit /store BCD /create /d “Win10” /application osloader

# Edit the BCD files with the returned GUID
$ bcdedit /store BCD /set {bootmgr} default {paste-your-guid}
$ bcdedit /store BCD /set {bootmgr} path \EFI\Microsoft\Boot\bootmgfw.efi
$ bcdedit /store BCD /set {bootmgr} displayorder {default}

# Run BCD in default context
$ bcdedit /store BCD /set {default} device partition=C:
$ bcdedit /store BCD /set {default} osdevice partition=C:
$ bcdedit /store BCD /set {default} path \Windows\System32\winload.efi
$ bcdedit /store BCD /set {default} systemroot \Windows
```

Now you can restart your computer.

>If you have multiple Windows Boot Managers after this, you can use [EasyUEFI](https://www.easyuefi.com/) to delete the extra entries, **before** your free trial ends.
