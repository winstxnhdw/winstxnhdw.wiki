## Connecting to Wi-Fi

If you do not use Wi-Fi, you may skip this step. You will need internet access to install various packages to complete the setup. You can connect to your Wi-Fi network by running the following shell commands.

```bash
# Enter the interactive prompt
$ iwctl

# List all the network adapters in your computer
$ device list

# Connect to your access point
$ station <device-name> connect <your-SSID>

# Enter the passphrase if any and exit
$ exit

# Test your internet connection
$ ping google.com
```

## Synchronising Packages

To prevent any errors that may occur later, it is important to synchronise your packages beforehand.

```bash
# Synchronise the time
$ timedatectl set-ntp true

# Pull the mirrorlist
mirror_url='https://archlinux.org/mirrorlist/?country=SG&protocol=https&ip_version=4&use_mirror_status=on'
curl -s $mirror_url | cut -c2- | sudo tee /etc/pacman.d/mirrorlist

# Synchronise your packages once more
$ pacman -Syyy
```
