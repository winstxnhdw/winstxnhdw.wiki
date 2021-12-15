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

# Synchronise your packages
$ pacman -Syyy
```

>I did not synchronise my packages, which caused many of the packages I installed to break.

You will also be installing Reflector, which helps to setup the initial list of updated mirrors. This installation will not be carried forward to your Arch.

```bash
# Install Reflector
$ pacman -S reflector

# Setup Reflector
$ reflector -c <your-country> -a 6 --sort rate --save /etc/pacman.d/mirrorlist

# Synchronise your packages once more
$ pacman -Syyy
```
