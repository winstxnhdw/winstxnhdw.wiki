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
timedatectl set-ntp true
```

Pull the mirrorlist and synchronise

```bash
curl https://winstn.netlify.app/update-mirrors.sh | sh
pacman -Syyy
```
