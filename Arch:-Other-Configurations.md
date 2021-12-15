## Connecting to Wi-Fi

```bash
# Allow iwd to receive IP addresses via DHCP
$ echo "EnableNetworkConfiguration=True" >> /etc/iwd/main.conf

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

## Install a AUR Helper

```bash
# Git clone yay to access the AUR
$ git clone https://aur.archlinux.org/yay.git
$ cd yay
$ makepkg -si
```