## Creating the Partitions

To mount your partitions, you need to identify which partition is which, and you can do that by typing the following command.

```bash
lsblk
```

Then you need to create a directory to mount your EFI and Windows partition.

```bash
mkdir -p /mnt/boot/efi
```

You will also have to create a partition for Arch by using cfdisk.

```bash
# Access the partition manager
$ cfdisk

# Make the file system
$ mkfs.ext4 /dev/type-your-partition-name
```

## Mounting the Partitions

Finally, we can mount the partitions with the following commands.

```bash
# Mount your Arch partition 
$ mount /dev/<arch-partition-name> /mnt

# Create a directory for the EFI
$ mkdir /mnt/boot/efi

# Mount your EFI partition
$ mount /dev/<efi-partition-name> /mnt/boot/efi

# Create a directory for Windows 10
$ mkdir /mnt/Win10

# Mount your Windows partition
$ mount /dev/<windows-partition-name> /mnt/Win10
```
