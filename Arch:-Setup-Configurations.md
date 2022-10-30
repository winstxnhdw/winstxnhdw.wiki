## Installing Essential Packages

This step covers the installation of certain packages that may be useful for you.
>If you know what you are doing, feel free to remove/add certain packages

```bash
# Replace intel-ucode with amd-ucode if you have a AMD processor
$ pacstrap -K /mnt base base-devel linux linux-firmware neovim git refind iwd dhcpcd intel-ucode
```

## Setup `fstab`

Before entering root, you should generate a fstab file.

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

>If this is your second time doing this installation, make sure you remove the fstab file before appending it again.
>
>```bash
>rm /mnt/etc/fstab
>```

Now you can enter root.

```bash
arch-chroot /mnt
```

## Syncing your Timezone

Within root, you should synchronise your clock with the following commands. First, you will have to find your city or region.

> In my case, I did `timedatectl list-timezones | grep Singapore`, which returned `Asia/Singapore`.

```bash
# Find your region
$ timedatectl list-timezones | grep <your-city>
```

Once you have found your region and city, you can proceed with the following.

```bash
# Link your region to the localtime file
$ ln -sf /usr/share/zoneinfo/<your-region>/<your-city> /etc/localtime

# Synchronise your system clock
$ hwclock --systohc
```

## Setup Locale

Now you can also edit your locale files by using Neovim. Using Neovim, you should uncomment the encoding standard you would like to use. To use Neovim, press 'I' to begin editing, and once you are done, press 'esc' then ':wq' to save.

```bash
# Edit the file with Neovim
$ nvim /etc/locale.gen

---------------------------
en_SG.UTF-8 UTF-8
en_SG ISO-8859-1
```

After uncommenting the encoding standard, you can run the following command to generate the locale files.

```bash
# Generate locale
$ locale-gen

# Change the line depending on which line you uncommented
$ echo "LANG=en_SG.UTF-8" >> /etc/locale.conf
```

## Setup Host

You will also need to edit your host files. The name of your host is anything of your choice.

```bash
echo "<your-hostname>" >> /etc/hostname
```

You will now need to configure your hosts file with the following.

```bash
$ nvim /etc/hosts

---------------------------------------------
# Satic table lookup for hostnames.
# See hosts(5) for details.
127.0.0.1     localhost
::1           localhost
127.0.1.1     <host-name>.localdomain     <host-name>
```

It is also essential to add a password for your root, which you can do through shell.

```bash
passwd
```

You will also need to add a user.

```bash
# Add a user
$ useradd -mG wheel <your-username>

# Set a password for the user
$ passwd <your-username>
```

## Setup Root Privileges

Now you need to give the user super user by editing the visudo file and uncommenting the first wheel group.

```bash
$ EDITOR=nvim visudo

---------------------------------------------
%wheel ALL=(ALL:ALL) ALL
```

## Installing Grub

> Welcome to potentially the saddest part of this documentation.

To install grub, you must run the following.

```bash
# Install Grub in the /boot folder
$ grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB

# Allow os-prober to search for other operating systems
$ echo "GRUB_DISABLE_OS_PROBER=true" >> /etc/default/grub

# Generate the configuration file
$ grub-mkconfig -o /boot/grub/grub.cfg
```

> Now pray that GRUB detects Windows. Most people fail here.

## Activate Services

```bash
# Autostart NetworkManager on reboot
$ systemctl enable iwd

# Autostart dhcpcd on reboot
$ systemctl enable dhcpcd.service
```

If GRUB does not detect Windows, find out which of the steps you have missed.

```bash
# Exit root
$ exit

# Unmount everything, ignore the busy warnings
$ umount -a

# Reboot your computer
$ reboot
```

## Update your mirrors

```bash
# Allow iwd to receive IP addresses via DHCP
$ echo "EnableNetworkConfiguration=True" >> /etc/iwd/main.conf

# Connect to your access point
$ iwctl station <device-name> connect <your-SSID>

# Synchronise the time
$ timedatectl set-ntp true

# Pull the mirrorlist
mirror_url='https://archlinux.org/mirrorlist/?country=SG&protocol=https&ip_version=4&use_mirror_status=on'
curl -s $mirror_url | cut -c2- | sudo tee /etc/pacman.d/mirrorlist

# Synchronise your packages once more
$ pacman -Syyy
```