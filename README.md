# Linux in Lenovo IdeaPad D330

- Linux Mint Debian Edition 7 x86_64.
- Kernel: 6.12.x

---

## Devices
| &nbsp; | 81H3 | 81MD | 82H0 | 
| :--- | :--- | :--- | :--- |
| Model | Lenovo IdeaPad D330-10IGM | Lenovo IdeaPad D330-10IGM | Lenovo IdeaPad D330-10IGL |
| Proccesor | Pentium | Celeron | Celeron |
| Graphics | UHD Graphics 605 | UHD Graphics 600 | UHD Graphics 605 |
| Resolution | 1920x1200 | 800x1280 | 800x1280 |
| Quality | FHD | HD | HD |
| Storage | 128 | 64 | 64 |
| RAM | 4 | 4 | 4 |

---

- BIOS: Turn off [10 sec power button] > Turn on [5 sec power button] > `Fn+F2`.<br>
- Boot Options: Turn off > Turn on > `Fn+F12`.

---

## Install

1. Go to BIOS options and disable Secure Boot.
3. Create USB Installer with [Linux Mint Debian Edition](https://linuxmint.com/download_lmde.php)
3. Boot from USB Installer<br>
> If blank screen, reboot again and again until working screen.<br>
4. Run Gparted and [convert it to GPT System Partition](https://github.com/lucasgabmoreno/linuxmint_lenovod330/blob/main/GPT.md).<br>
```
Internal storage:
/EFI boot partition 1024 MB logic  (Flags: boot, esp)
/ (root) (use all free space) logic
/swap 2048 MB
```
5. Run Linux Mint Installer and install
---

## Postinstall

1. Start Linux Mint, if black screen, reboot again and again until screen works.
2. Run `mintupate` and upgrade all software
3. If the fix I submitted in [issue #13225](https://gitlab.freedesktop.org/drm/i915/kernel/-/work_items/13225) has already been applied upstream, simply update your kernel. Otherwise, please install the [patched kernel](https://github.com/lucasgabmoreno/linuxmint_lenovod330/releases):
```
d=$(mktemp -d) && chmod 755 "$d" && cd "$d" && \
curl -fsSL https://api.github.com/repos/lucasgabmoreno/linuxmint_lenovod330/releases/latest \
| grep -oP '"browser_download_url":\s*"\K[^"]+\.deb(?=")' \
| wget -i - && \
sudo apt install ./*.deb && \
k=$(for f in ./linux-image-*.deb; do dpkg-deb -c "$f"; done | grep -oP '/boot/vmlinuz-\S+' | head -n1) && \
[ -n "$k" ] && [ -f "$k" ] && \
sudo mkdir -p /etc/default/grub.d && \
printf 'GRUB_DEFAULT=0\nGRUB_TOP_LEVEL="%s"\n' "$k" | sudo tee /etc/default/grub.d/99-d330.cfg && \
sudo update-grub
```

3. Run Terminal and apply some fixes:
```
echo "==> Installing required dependencies..."
sudo apt update
sudo apt install -y zram-tools iio-sensor-proxy xserver-xorg-video-intel usbutils libglib2.0-bin

echo "==> Enabling touch gestures in Firefox..."
echo export MOZ_USE_XINPUT2=1 | sudo tee /etc/profile.d/use-xinput2.sh > /dev/null

echo "==> Configuring Intel graphics to prevent screen tearing (TearFree)..."
echo -e 'Section "Device"\n Identifier "Intel Graphics"\n Driver "Intel"\n Option "DRI" "3"\n Option "AccelMethod" "sna"\n Option "TearFree" "true"\n Option "VSync" "false"\n Option "TripleBuffer" "false"\nEndSection' | sudo tee /etc/X11/xorg.conf.d/20-intel.conf > /dev/null

echo "==> Fixing accelerometer orientation (IdeaPad D330)..."
echo -e '# IdeaPad D330-10IGM (both 81H3 and 81MD product names)\nsensor:modalias:acpi:BOSC0200*:dmi:*:svnLENOVO:*:pvrLenovoideapadD330-10IGM:*\n ACCEL_MOUNT_MATRIX=0, 1, 0; -1, 0, 0; 0, 0, 1\n\n# IdeaPad D330-10IGL(82H0)\nsensor:modalias:acpi:BOSC0200*:dmi:*:svnLENOVO:*:pvrLenovoideapadD330-10IGL:*\n ACCEL_MOUNT_MATRIX=0, 1, 0; -1, 0, 0; 0, 0, 1' | sudo tee /etc/udev/hwdb.d/61-sensor-local.hwdb > /dev/null

echo "==> Setting the system to prefer RAM over swap..."
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf > /dev/null

echo "==> Applying RAM fixes (zram)..."
sudo sed -i.bak -E '/^[# ]*(PERCENT|ALGO|ALGORITHM)=/d' /etc/default/zramswap && printf '%s\n' PERCENT=60 ALGO=zstd ALGORITHM=zstd | sudo tee -a /etc/default/zramswap >/dev/null && sudo systemctl restart zramswap

echo "==> Resetting sensors..."
sudo systemd-hwdb update
sudo udevadm trigger -v -p DEVNAME=/dev/iio:device0
sudo service iio-sensor-proxy restart

echo "==> Setting up the touchpad toggle shortcut..."
gsettings set org.cinnamon.desktop.keybindings.media-keys touchpad-toggle "['XF86TouchpadToggle', '<Primary><Super>XF86TouchpadToggle', '<Primary><Super>0xca']"

echo "==> Hiding ACPI warnings at boot..."
sudo sed -i.bak 's|^[[:space:]]*GRUB_CMDLINE_LINUX_DEFAULT=.*|GRUB_CMDLINE_LINUX_DEFAULT="quiet splash loglevel=3 fbcon=nodefer video=efifb:nobgrt"|' /etc/default/grub.d/50_lmde.cfg && sudo update-grub

read -r -p "Do you agree to disable the main (rear) camera, so the front camera is always used by default for video calls? [y/N] " answer
if [[ "$answer" =~ ^[Yy]([Ee][Ss])?$ ]]; then
    echo "==> Running: disabling the rear camera..."
    WEBCAM=$(echo $(lsusb | grep Camera\ 5M) | awk -F " " '{print $6; exit}')
    ID_VENDOR=$(echo $WEBCAM | awk -F ":" '{print $1; exit}')
    ID_PRODUCT=$(echo $WEBCAM | awk -F ":" '{print $2; exit}')
    if [[ -n "$ID_VENDOR" && -n "$ID_PRODUCT" ]]; then
        echo -e ACTION\=\=\"add\"\, ATTR\{idVendor\}\=\=\"$ID_VENDOR\"\,\ ATTR\{idProduct\}\=\=\"$ID_PRODUCT\"\,\ RUN\=\"\/bin\/sh \-c\ \'echo\ 1\ \>\/sys\/\\\$devpath\/remove\'\" | sudo tee /etc/udev/rules.d/40-disable-internal-webcam.rules > /dev/null
        echo "==> Rear camera will be disabled after reboot."
    else
        echo "==> Rear camera (Camera 5M) not found. No changes made."
    fi
else
    echo "==> Skipped. The rear camera remains enabled."
fi

echo "==> Done. Check for any errors above and reboot to apply the changes."
```
