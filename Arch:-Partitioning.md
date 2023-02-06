## Creating the Partitions

To mount your partitions, you need to identify which partition is which, and you can do that by typing the following command.

```bash
lsblk
```

Then you need to create a directory to mount your EFI and Windows partition.

```bash
mkdir -p /mnt/boot
mkdir /mnt/Win10
```

You will also have to create a partition for Arch by using `cfdisk`.

```bash
cfdisk
```

Make the ext4 file system

```bash
mkfs.ext4 /dev/type-your-partition-name
e2label /dev/type-your-partition-name "Arch Linux"
```

## Mounting the Partitions

Finally, we can mount the partitions with the following commands.

```bash
# Mount your Arch partition 
mount /dev/<arch-partition-name> /mnt

# Mount your EFI partition
mount /dev/<efi-partition-name> /mnt/boot/efi

# Mount your Windows partition
mount /dev/<windows-partition-name> /mnt/Win10
```
