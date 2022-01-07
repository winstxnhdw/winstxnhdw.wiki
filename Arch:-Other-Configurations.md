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


## Install a Window Manager

Here, we install i3-gaps and other packages that will help with setting up i3.

```bash
# Install i3-gaps and other relevant packages
$ yay -Syu xorg i3-gaps alacritty dmenu
```

## Install a Display Manager

Here, we install ly, a minimalist display manager.

```bash
# Install the ly display manager
$ yay -Syu ly

# Autostart ly on reboot
$ sudo sytemctl enable ly.service
```

## Install a Shell

`fish` is a smart and user-friendly command line shell for Linux.

```bash
# Install fish
$ yay -Syu fish

# Change fish to the default shell
$ chsh -s /bin/fish

# Set your nvim as your default editor
$ set -Ux EDITOR nvim
$ set -Ux VISUAL nvim
$ set -Ux SUDO_EDITOR nvim

# Initialise fish
$ fish
```

## Install Bluetooth

```bash
# Install BlueZ
$ yay -Syu bluez bluez-utils

# Autostart Bluetooth or reboot
$ systemctl enable bluetooth.service
```

Enable and check if your bluetooth module is enabled.

```bash
$ modprobe btusb
$ lsmod | grep btusb
-----------------------------------------
btrtl                  28672  1 btusb
btbcm                  24576  1 btusb
btintel                45056  1 btusb
bluetooth             749568  30 btrtl,btintel,btbcm,bnep,btusb
```

Enter the bluetooth command-line interface.

```root
# power on
# agent on
# default-agent
```

Scan for your device.

```root
# scan on
-----------------------
Discovery started
[CHG] Controller 5C:F3:70:88:89:04 Discovering: yes
[NEW] Device 7B:AD:84:DB:3D:BB 7B-AD-84-DB-3D-BB
[NEW] Device 49:82:6A:10:DD:A5 49-82-6A-10-DD-A5
[NEW] Device 61:6F:31:5B:7E:99 61-6F-31-5B-7E-99
[CHG] Device F4:DD:C8:4E:FA:C4 ServicesResolved: no
[CHG] Device F4:DD:C8:4E:FA:C4 Connected: no
[NEW] Device F4:DD:C8:4E:FA:C5 MX Master 3

```

Pair and connect with device.

```root
# scan off
# trust F4:DD:C8:4E:FA:C5
# pair F4:DD:C8:4E:FA:C5
# connect F4:DD:C8:4E:FA:C5
```

Set bluetooth module to autostart by setting `AutoEnable` to `true`.

```bash
$ sudo vim /etc/bluetooth/main.conf
---------------------------------------
AutoEnable=true
```

## Fonts

```bash
yay -Syu ttf-fira-code nerd-fonts-fira-code adobe-source-han-sans-kr-fonts adobe-source-han-sans-jp-fonts adobe-source-han-serif-jp-fonts adobe-source-han-sans-cn-fonts adobe-source-han-sans-tw-fonts
```

## Other Installations

```bash
yay -Syu pulseaudio pulseaudio-alsa pulseaudio-bluetooth pavucontrol polybar feh flameshot picom pfetch ranger
```

## Reboot

``` bash
sudo reboot
```
