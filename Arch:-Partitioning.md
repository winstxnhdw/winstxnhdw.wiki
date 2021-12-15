## Creating the Partitions

To mount your partitions, you need to identify which partition is which, and you can do that by typing the following command.

```bash
lsblk
```

Then you need to create a directory to mount your EFI and Windows partition.

```bash
mkdir -p /mnt/boot
```

You will also have to create a partition for Arch by using cfdisk.

Access the partition manager

```bash
cfdisk
```

Make the file system

```bash
mkfs.ext4 /dev/type-your-partition-name
```

## Mounting the Partitions

Finally, we can mount the Arch partition.

```bash
mount /dev/<arch-partition-name> /mnt
```

Create a directory for the EFI

```bash
mkdir /mnt/boot/efi
```

Mount the EFI partition

```bash
mount /dev/<efi-partition-name> /mnt/boot/efi
```

Create a directory for Windows 10

```bash
mkdir /mnt/Win10
```

Mount the Windows partition

```bash
mount /dev/<windows-partition-name> /mnt/Win10
```
