## rtl8188eus v5.3.9


# THESE DRIVERS IS DEPRECATED.
# Use the mac80211 drivers over at [https://github.com/lwfinger/rtw88](https://github.com/lwfinger/rtw88)



# Realtek rtl8188eus &amp; rtl8188eu &amp; rtl8188etv WiFi drivers

[![Monitor mode](https://img.shields.io/badge/monitor%20mode-supported-brightgreen.svg)](#)
[![Frame Injection](https://img.shields.io/badge/frame%20injection-supported-brightgreen.svg)](#)
[![MESH Mode](https://img.shields.io/badge/mesh%20mode-supported-brightgreen.svg)](#)
[![GitHub issues](https://img.shields.io/github/issues/aircrack-ng/rtl8188eus.svg)](https://github.com/aircrack-ng/rtl8188eus/issues)
[![GitHub forks](https://img.shields.io/github/forks/aircrack-ng/rtl8188eus.svg)](https://github.com/aircrack-ng/rtl8188eus/network)
[![GitHub stars](https://img.shields.io/github/stars/aircrack-ng/rtl8188eus.svg)](https://github.com/aircrack-ng/rtl8188eus/stargazers)
[![GitHub license](https://img.shields.io/github/license/aircrack-ng/rtl8812au.svg)](https://github.com/aircrack-ng/rtl8188eus/blob/master/LICENSE)<br>
[![Android](https://img.shields.io/badge/android%20(8)-supported-brightgreen.svg)](#)
[![aircrack-ng](https://img.shields.io/badge/aircrack--ng-supported-blue.svg)](#)


# Supports
* Android 12/13
* MESH Support
* Monitor mode
* Frame injection
* Up to kernel v6.5+
... And a bunch of various wifi chipsets

# Howto build/install
1. Compile and install the driver:
```
cd rtl8188eus
make && sudo make install
```
2. Blacklist another drivers in order to use this one:
```
echo 'blacklist r8188eu' | sudo tee -a '/etc/modprobe.d/realtek.conf'
echo 'blacklist rtl8xxxu' | sudo tee -a '/etc/modprobe.d/realtek.conf'
```
3. `reboot` or remove all drivers related to RTL8188 and reload this one:
```
rmmod r8188eu rtl8xxxu 8188eu
modprobe 8188eu
```

# Backup & Revert (keep stock drivers safe)
Note: `rmmod` only unloads a driver from memory (RAM) for the current session; it does **not** delete the driver files on disk. To also keep a local backup inside `backup/$(uname -r)/` before switching drivers:

### 1. Save a local backup
```bash
KVER=$(uname -r)
mkdir -p "backup/$KVER"
find "/lib/modules/$KVER/kernel/drivers" \( -name 'r8188eu.ko*' -o -name 'rtl8xxxu.ko*' \) -exec cp -p {} "backup/$KVER/" \;
[ -f /etc/modprobe.d/realtek.conf ] && cp -p /etc/modprobe.d/realtek.conf "backup/$KVER/realtek.conf.bak"
```

### 2. Unload conflicting modules and load `8188eu` (without rebooting)
```bash
sudo modprobe -r r8188eu rtl8xxxu 8188eu 2>/dev/null || true
sudo modprobe 8188eu
```

### 3. Revert back to the stock kernel driver in the future
```bash
sudo modprobe -r 8188eu 2>/dev/null || true
sudo make uninstall
sudo rm -f /etc/modprobe.d/realtek.conf
# If stock module files were deleted or moved, restore them from backup/$(uname -r)/:
# sudo cp -p backup/$(uname -r)/rtl8xxxu.ko* /lib/modules/$(uname -r)/kernel/drivers/net/wireless/realtek/rtl8xxxu/
sudo depmod -a "$(uname -r)"
sudo modprobe rtl8xxxu || sudo modprobe r8188eu
```

# MONITOR MODE howto
Use these steps to enter monitor mode.
```
sudo airmon-ng check kill
sudo ip link set <interface> down
sudo iw dev <interface> set type monitor
```
Frame injection test may be performed with
(after kernel v5.2 scanning is slow, run a scan or simply an airodump-ng first!)
```
sudo aireplay-ng -9 <interface>
```

# NetworkManager configuration
Add these lines below to "NetworkManager.conf" and ADD YOUR ADAPTER MAC below [keyfile]
This will make the Network-Manager ignore the device, and therefore don't cause problems.
```
[device]
wifi.scan-rand-mac-address=no

[ifupdown]
managed=false

[connection]
wifi.powersave=0

[main]
plugins=keyfile

[keyfile]
unmanaged-devices=mac:A7:A7:A7:A7:A7
```

# Credits
Realtek       - https://www.realtek.com<br>
Alfa Networks - https://www.alfa.com.tw<br>
aircrack-ng.  - https://www.aircrack-ng.org<br>
<br>
And all those who may be using or contributing to it of anykind. Thanks!<br>
