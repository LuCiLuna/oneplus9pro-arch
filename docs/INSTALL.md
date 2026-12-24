# Install guide

> **This erases the phone and can brick it.** It has only been done on one T-Mobile LE2127, and
> never from scratch in this exact order, so treat it as a detailed map, not a tested script.
> Steps 5 and 6 are the least proven: that phone reached its current layout through a different
> route (see [How this phone got here](#how-this-phone-got-here)).

**Never write to** `xbl`, `persist`, `modem`, the EFS partitions or `param`.

## What you need

- A OnePlus 9 Pro with an **unlocked bootloader**, running LineageOS with root, so you can copy firmware
- The stock firmware level this was tested on: the bootloader from OxygenOS 13.1.0.593, as used by LineageOS 24
- A Linux PC with `fastboot`, `mkbootimg` and `unpack_bootimg`. To build the kernel yourself instead
  of using a release, also `aarch64-linux-gnu-gcc`, `cpio`, `dtc`, `curl` and the usual kernel build tools

## 1. Back up your phone

From rooted Android, copy **every** partition to your PC, or at the very least `persist`, `modem_a`,
`modem_b`, `modemst1`, `modemst2`, `fsg`, `fsc`, `boot_*`, `vendor_boot_*`, `dtbo_*` and `vbmeta_*`.
Keep these safe. `persist` and the EFS partitions can't be replaced.

## 2. Copy your files from Android

Android is about to be wiped, so copy these now, as root:

| From the phone | Used for |
|---|---|
| `/vendor/firmware/` | GPU, video and IPA firmware |
| `/vendor/firmware_mnt/image/` | DSP, modem and Wi-Fi firmware |
| `/odm/etc/wifi/bdwlan.elf`, `/odm/etc/wifi/regdb.bin` | Wi-Fi board data and regulatory database |
| `/mnt/vendor/persist/sensors/registry/registry/` | **Your phone's** sensor calibration |

Don't share it or post it publicly. Also keep `vendor_boot.img` from your LineageOS build.

You don't need to note down the Wi-Fi or Bluetooth address: the chip has no addresses of its own,
and `op9-addresses.service` reads both from the modem at boot, as stock does, so one kernel serves
every phone.

## 3. Get the kernel

Each [release](https://github.com/LuCiLuna/oneplus9pro-arch/releases) has the kernel `Image`, a
`modules-*.tar.zst` tarball, the `initramfs.gz` and the two scripts that pack a boot image, built
by CI from the tagged kernel config and patches. Download those and go on to step 4.

To build it yourself instead:

```sh
kernel/build.sh work
initramfs/busybox.sh work/busybox
initramfs/build.sh work/busybox work/initramfs.gz
```

This produces `work/build/arch/arm64/boot/Image`, modules in `work/modroot` and the initramfs.
`initramfs/busybox.sh` builds the static busybox the initramfs needs; distribution builds often
lack its `telnetd` and `udhcpd` applets (Alpine's `busybox-static`, for one). The build has no
addresses in it. `WIFI_MAC="aa bb cc dd ee ff" BT_ADDR="aa bb cc dd ee ff" kernel/build.sh work`
bakes a phone's own into the device tree instead, which is no longer needed.

## 4. Build the boot image

The bootloader rejects any image without the stock device trees attached. They're OnePlus's, so
releases don't carry them: the script takes them from your `vendor_boot.img`.

```sh
scripts/op9-boot-image.sh vendor_boot.img Image initramfs.gz op9-boot.img
```

With a kernel you built, use `work/build/arch/arm64/boot/Image` and `work/initramfs.gz`.

### Test it before flashing

```sh
fastboot boot op9-boot.img
```

This changes nothing on the phone. Send the command **once**. The bootloader takes a few seconds
to hand over, and repeating bootloader commands in a loop can change the active slot. The screen
works with `fastboot boot` on the tested phone. If yours stays black, look for USB networking:

```sh
sudo ip addr add 172.16.42.2/24 dev <usb interface>
telnet 172.16.42.1
```

That shell is an **unauthenticated root shell** over USB. It's only there while the phone is in
the initramfs, which is where it stays until there's a root filesystem to start. Releases before
v0.3 couldn't bring USB up at this stage, so use v0.3 or later for this test. If the shell doesn't
appear, your model may need different device tree IDs. Please open an issue. To get this shell on a
phone with a root filesystem, add `op9.noswitch` to the kernel command line (`CMDLINE=` for
`op9-boot-image.sh`).

## 5. Create the root filesystem

The initramfs looks for an ext4 filesystem on a partition named `linux`, then on `userdata`. This guide
uses `userdata`; `linux` is for phones that keep Android's `userdata` next to it. Build the filesystem
on your PC:

```sh
truncate -s 8G root.img
mkfs.ext4 -L op9root root.img
sudo mount root.img /mnt/op9
sudo bsdtar -xpf ArchLinuxARM-aarch64-latest.tar.gz -C /mnt/op9
sudo cp -a rootfs/. /mnt/op9/
sudo tar -C /mnt/op9/usr -xf modules-*.tar.zst     # from a release
sudo cp -a work/modroot/lib/modules /mnt/op9/usr/lib/   # or from your own build
```

### Firmware

Rebuild the split images and place them where the kernel expects them:

```sh
FW=/mnt/op9/usr/lib/firmware/qcom/sm8350/OnePlus/lemonade
sudo mkdir -p $FW
for n in adsp cdsp slpi modem; do
    sudo tools/pil-squash.py $FW/$n.mbn image/$n.mdt
done
for n in a660_zap ipa_fws vpu20_4v; do
    sudo tools/pil-squash.py $FW/$n.mbn firmware/$n.mdt
done
sudo cp image/*.jsn firmware/a660_sqe.fw firmware/a660_gmu.bin $FW/
sudo cp -r image/modem_pr $FW/     # carrier configs the modem reads at boot
sudo ln -s sm8350/OnePlus/lemonade/a660_sqe.fw /mnt/op9/usr/lib/firmware/qcom/a660_sqe.fw
sudo ln -s sm8350/OnePlus/lemonade/a660_gmu.bin /mnt/op9/usr/lib/firmware/qcom/a660_gmu.bin

for d in WCN6855/hw2.0 WCN6855/hw2.1; do
    W=/mnt/op9/usr/lib/firmware/updates/ath11k/$d
    sudo mkdir -p $W
    sudo cp image/amss.bin image/m3.bin regdb.bin $W/
    sudo cp bdwlan.elf $W/board.bin
done
```

Bluetooth firmware comes from Arch's `linux-firmware-atheros` package.

### Sensor calibration

```sh
Q=/mnt/op9/usr/share/qcom/sm8350/OnePlus/lemonade/sensors/registry
sudo mkdir -p $Q
sudo cp -r <your persist copy>/registry $Q/registry
echo "version=4" | sudo tee $Q/sns_reg_version
```

## 6. Flash

```sh
sudo umount /mnt/op9
img2simg root.img root.simg
adb reboot bootloader
fastboot flash userdata root.simg     # ERASES ALL ANDROID DATA
fastboot flash boot_a op9-boot.img
fastboot set_active a
fastboot reboot
```

The "orange state" warning at boot is normal. Leave `dtbo_a` and `vbmeta_a` stock. The filesystem
is only 8 GB at this point, so grow it once booted with `resize2fs /dev/op9/userdata`.

To reach the bootloader again from Linux, run `systemctl reboot --reboot-argument=bootloader`.

## 7. Set up Arch

Share your PC's internet over USB with `scripts/op9-nat.sh`, then log in from your PC. Arch Linux
ARM's defaults are `alarm/alarm` and `root/root`. **Change both, especially before using Wi-Fi.**
Phosh runs as the account with UID 1000, which is `alarm`. To use another account, change
`User=` in `/etc/systemd/system/phosh.service`.

```sh
ssh alarm@172.16.42.1
```

On the phone:

```sh
pacman-key --init && pacman-key --populate archlinuxarm
pacman -Syu
pacman -S --needed phosh phoc phosh-mobile-settings squeekboard gnome-console gnome-control-center \
    gnome-keyring networkmanager mesa vulkan-freedreno pipewire-libcamera libcamera libcamera-ipa \
    libcamera-tools snapshot firefox iw alsa-utils linux-firmware-atheros bluez bluez-utils feedbackd \
    libnotify swh-plugins zram-generator gvfs-smb gvfs-nfs gvfs-wsdd gvfs-dnssd gvfs-mtp gvfs-gphoto2 \
    gvfs-afc gvfs-goa
systemctl enable phosh NetworkManager bluetooth touchboost rtc-offset rtc-offset-save.timer op9-boot-successful op9-addresses systemd-pstore op9-lockup-watch op9-sunlight-hbm
systemctl set-default graphical.target
```

`zram-generator` reads `/etc/systemd/zram-generator.conf` from `rootfs/` and gives the phone about
5.4 GB of compressed swap in RAM from the next boot, which doesn't wear the flash. Without any swap,
one program filling the 11 GB froze the whole phone for minutes.

The `gvfs-*` packages are the Files app's backends for other devices. Without them its Network view
stays empty, and Connect to Server keeps its button greyed out for an `smb://` address, which it
doesn't recognize. `gvfs-wsdd` finds Windows and Samba file servers (most NASes), `gvfs-dnssd`
finds devices that announce themselves over mDNS, and `gvfs-smb` and `gvfs-nfs` open their shares.
`gvfs-mtp`, `gvfs-gphoto2` and `gvfs-afc` cover Android phones, cameras and iPhones plugged in over
USB, and `gvfs-goa` adds the drives of accounts from Settings → Online Accounts.

`op9-addresses` gives Wi-Fi and Bluetooth the phone's own addresses, read from the modem with
`qmicli` once `rmtfs` has started it. That's step 13, so until the modem services are installed,
Wi-Fi runs with the firmware's placeholder address, which every phone shares, and Bluetooth has
no adapter.

`tools/` has source for `touchboost`, `op9-slot` and `alert-slider`, which those services run.
Cross-compile them statically and put them in `/usr/local/bin`:

```sh
aarch64-linux-gnu-gcc -static -O2 -o touchboost tools/touchboost.c
aarch64-linux-gnu-gcc -static -O2 -o op9-slot tools/op9-slot.c
aarch64-linux-gnu-gcc -static -O2 -o alert-slider tools/alert-slider.c
```

**Don't skip `op9-slot`.** On every boot, `op9-boot-successful` uses it to tell the bootloader
the slot booted fine. Without it, the bootloader counts down that slot's retries. After about
seven boots it marks the slot unbootable and switches to the other one, which looks like a brick.
If `op9-slot` is missing, the service fails and logs an error to the kernel log. When the phone
boots through UEFI, the kernel isn't told the slot, and the service marks the active slot instead.
Check with:

```sh
sudo op9-slot show     # the slot you booted should say successful=1
```

Then, logged in as `alarm`, turn on the alert slider and the charging notification. The `gsettings`
lines stop that notification popping up on the home screen, and let it light the screen when
charging starts:

```sh
systemctl --user enable --now op9-alert-slider op9-charge-status
app=org.gnome.desktop.notifications.application:/org/gnome/desktop/notifications/application/op9-charge-status/
gsettings set $app application-id op9-charge-status.desktop
gsettings set $app show-banners false
gsettings set org.gnome.desktop.notifications application-children "['op9-charge-status']"
gsettings set sm.puri.phosh.notifications wakeup-screen-triggers "['urgency','category']"
gsettings set sm.puri.phosh.notifications wakeup-screen-categories "['device.added']"
```

If you use `fastfetch`, the config in `/etc/xdg/fastfetch/` from `rootfs/` shows the charger and
whether the battery is charging, which fastfetch can't tell on its own here. A config of your own in
`~/.config/fastfetch` replaces it.

## 8. Patched packages

Five programs need patches. Each folder in `userspace/` has a `PKGBUILD` that builds a package
named `<name>-op9`, which replaces the stock Arch package. Build them on the phone as `alarm`:

```sh
sudo pacman -S --needed base-devel git
cp -r userspace ~/op9-pkgs
for d in hexagonrpc iio-sensor-proxy wlroots phoc libcamera; do
    (cd ~/op9-pkgs/$d && makepkg -si --nocheck) || break
done
```

`makepkg -si` asks before replacing each stock package. Answer yes. The whole set takes about
5 minutes on the phone. Pacman won't replace an `-op9` package with the stock one on updates. If
a later Arch update needs a newer version, the update stops with a dependency error instead.
Then update that folder's `pkgver` and patch.

| Folder | Package | Base version | Why it's needed |
|---|---|---|---|
| `userspace/wlroots` | `wlroots0.20-op9` | 0.20.2 | Without it, wlroots rejects Phosh's home bar and Phosh crashes |
| `userspace/phoc` | `phoc-op9` | 0.57.0 | Layout stalls, and display modes other than the preferred one |
| `userspace/libcamera` | `libcamera-op9` | 0.7.2 | Correct white balance, sensor support and autofocus. Replaces `libcamera` and `libcamera-ipa` |
| `userspace/hexagonrpc` | `hexagonrpc-op9` | [linux-msm/hexagonrpc](https://github.com/linux-msm/hexagonrpc) `da7a374` | Sensors: lets the DSP read and write its registry. Also creates the `fastrpc` user |
| `userspace/iio-sensor-proxy` | `iio-sensor-proxy-op9` | 3.9 | Auto-rotate |

`userspace/phosh-op9-quick-settings` isn't a patched package but two new Phosh quick settings:
**Touch 240 Hz** (the controller's maximum, about 235 Hz, instead of 120 Hz) and
**Natural colour** (sRGB colours, like stock's Natural mode, instead of the panel's wide-gamut
Vivid look). Each remembers its setting across reboots. Build it the same way, then add both to
Quick Settings and restart Phosh:

```sh
(cd ~/op9-pkgs/phosh-op9-quick-settings && makepkg -si)
gsettings set sm.puri.phosh.plugins quick-settings \
    "['op9-touch-rate-quick-setting', 'op9-natural-colour-quick-setting']"
sudo systemctl restart phosh
```

It's built against Phosh 0.57.0's source, so rebuild it with a matching `_phoshver` when Phosh
is upgraded.

After `hexagonrpc-op9` is installed, give the sensor registry to its user and start the sensors:

```sh
sudo chown -R fastrpc:fastrpc /usr/share/qcom/sm8350/OnePlus/lemonade/sensors/registry
sudo systemctl enable --now hexagonrpcd-sdsp
sudo systemctl restart iio-sensor-proxy
```

## 9. Firefox hardware video decoding

Firefox needs a private patched FFmpeg library for this:

```sh
firefox/build.sh       # Cross-builds FFmpeg 9.0.2 with the patch
```

On the phone, install these in `/opt/firefox-ffmpeg/lib/`:

- `libavcodec.so.63` from the build
- `libnoffvpx.so`, built with `aarch64-linux-gnu-gcc -shared -fPIC -O2 -o libnoffvpx.so firefox/noffvpx.c`

Then put `firefox/firefox.desktop` in `~/.local/share/applications/` and `firefox/user.js` in your
Firefox profile. The library must match Arch's FFmpeg version, so a major FFmpeg update can drop
Firefox back to software decoding until you rebuild it.

## 10. Firefox phone layout

[`mobile-config-firefox`](https://gitlab.postmarketos.org/postmarketOS/mobile-config-firefox) from
postmarketOS gives Firefox a phone interface and asks sites for their mobile versions. It isn't in
the Arch Linux ARM repos, so take the files from Alpine's package. Check
[Alpine's package page](https://pkgs.alpinelinux.org/package/edge/community/aarch64/mobile-config-firefox)
for the current version; this was tested with 5.5.2 on Firefox 159.

```sh
curl -LO https://dl-cdn.alpinelinux.org/alpine/edge/community/aarch64/mobile-config-firefox-5.5.2-r0.apk
mkdir mcf && tar -xzf mobile-config-firefox-5.5.2-r0.apk -C mcf
```

On the phone, copy these from `mcf/usr/lib/` into the same place under `/usr/lib/`:

- `mobile-config-firefox/`
- `firefox/mobile-config-autoconfig.js`
- `firefox/defaults/pref/mobile-config-prefs.js`

The package also has `firefox/distribution/policies.json`, which is optional and was left out here.
It changes the default search engine to DuckDuckGo, removes other search engines and installs
uBlock Origin. To undo the layout, delete the three items above and restart Firefox.

## 11. Android apps (Waydroid)

**This needs the 7.3 kernel of [v0.2](https://github.com/LuCiLuna/oneplus9pro-arch/releases/tag/v0.2).**
Linux 7.4 dropped the C binder driver for one in Rust, which this build doesn't include, so Waydroid
can't start on it.

The 7.3 config has what Waydroid needs: binder, PSI, nftables NAT and Android's policy
routing and packet filters. Without the policy routing, Android has no internet.

```sh
pacman -S --needed waydroid dnsmasq wtype
waydroid init -s GAPPS        # or leave out -s GAPPS for no Google apps; downloads about 1.5 GB
systemctl enable --now waydroid-container
```

Then open **Waydroid** from the app grid as `alarm`. Android 13 takes about 20 seconds to start.
If its sound is too quiet, raise the volume inside Android's settings.

For Google Play, get the device ID and register it at
<https://www.google.com/android/uncertified>, wait a few minutes, then restart Android:

```sh
waydroid shell -- sqlite3 /data/data/com.google.android.gsf/databases/gservices.db \
    "select value from main where name = 'android_id';"
```

`rootfs/` has a **Stop Android** launcher (`/usr/local/bin/waydroid-stop`). Android keeps using
battery while it runs, even with its window closed.

## 12. No app loading splash

Phosh shows a splash until an app's window appears, which often outlasts the app's own startup
here. `op9-no-splash` writes copies of the launchers that skip it into
`~/.local/share/applications`, and the pacman hook in `rootfs/` reruns it after installs. Run it
once as `alarm`, and `op9-no-splash --undo` to remove the copies.

## 13. Modem

The modem needs three services that Arch Linux ARM doesn't package, and a ModemManager with two
upstream crash fixes and a GPS fix: the modem only starts its GPS engine after the phone side
registers as its "master client", which Android's location service does and ModemManager doesn't.
That build is `modemmanager-op9` (with `libmm-glib-op9`), which replaces the stock packages the
way the step 8 packages do, so a later Arch update can't put the unpatched ModemManager back
without a dependency error. Build them on the phone like the packages in step 8, `qrtr` first:

```sh
sudo pacman -S --needed vala gobject-introspection bash-completion
for d in qrtr rmtfs tqftpserv modemmanager 81voltd; do
    (cd ~/op9-pkgs/$d && makepkg -si) || break
done
sudo systemctl enable --now tqftpserv op9-sim-provision 81voltd ModemManager
sudo systemctl start rmtfs     # starts by itself on later boots
```

The modem firmware doesn't open a session for the SIM by itself (on Android the radio layer
does), so `op9-sim-provision` does it at boot, before ModemManager starts. A SIM inserted while
the phone is running needs `sudo systemctl restart op9-sim-provision ModemManager`.

Calls on carriers without 3G, such as AT&T, need VoLTE. The modem's own IMS stack handles it, but
it first asks the phone side to bring up the `ims` data connection, which Android's
`imsdatadaemon` does. `81voltd` answers that request through ModemManager, and the `rootfs/`
drop-in starts it before ModemManager so the request at power-on isn't missed. The modem picks
its carrier configuration, such as "VoLTE-ATT", from the SIM by itself.

Call audio runs inside the audio DSP, not through PipeWire. `op9-callaudio` (in `rootfs/`) opens
the DSP voice path while a call is active and takes over callaudiod's D-Bus name, so the call
screen's speaker and mute buttons work. Install the dialer and messaging apps and turn it on as
`alarm`:

```sh
sudo pacman -S gnome-calls chatty python-gobject
systemctl --user enable --now op9-callaudio
```

`op9-callaudio` is a Python program that talks to D-Bus through `python-gobject` and sets the
mixer with `amixer` from `alsa-utils`, which step 7 installed.

For picture messages, build `userspace/mmsd-tng` (it needs `c-ares`) and run
`systemctl --user enable --now mmsd-tng` as `alarm`. On first run it writes
`~/.mms/modemmanager/mms`. If it can't find your carrier, stop it and set `CarrierMMSC`,
`CarrierMMSProxy` and `MMS_APN` there. For AT&T: `http://mmsc.mobile.att.net`,
`proxy.mobile.att.net:80` and `nrphone`. Sending and receiving pictures both work with these
settings.

`op9-sim-provision` opens the session for the first USIM in SIM slot 1. The second slot and eSIM
haven't been tried.

During a call, audio only goes to the earpiece or the speaker. Wired and Bluetooth headsets aren't
routed yet; see [STATUS](STATUS.md).

Add mobile data with your carrier's APN, for example AT&T's `nrphone`:

```sh
sudo nmcli connection add type gsm ifname '*' con-name 'Mobile data' apn nrphone
```

A data-only line can need its APN for the LTE attach as well, or the modem stays "searching" with
signal. AT&T's `NRBROADBAND` lines do: the modem's stored attach APN is a phone one, and the network
rejects it. The modem forgets the setting at every reboot (`rmtfs -r`, below), so have
NetworkManager set it each time. Allow only PAP and CHAP: those are all the modem stores, and if
NetworkManager asks for more, the setting never reads back the same and it retries forever,
power-cycling the radio each time.

```sh
sudo nmcli connection add type gsm ifname '*' con-name 'Mobile data' apn NRBROADBAND \
    gsm.initial-eps-bearer-configure yes gsm.initial-eps-bearer-apn NRBROADBAND \
    gsm.initial-eps-bearer-noauth no gsm.initial-eps-bearer-refuse-eap yes \
    gsm.initial-eps-bearer-refuse-mschap yes gsm.initial-eps-bearer-refuse-mschapv2 yes
```

To keep a profile per SIM, add `gsm.sim-id` with the SIM's ICCID (`mmcli -i 0 | grep iccid`).

`rmtfs` serves the modem's storage from the `modemst1`, `modemst2`, `fsg` and `fsc` partitions.
The packaged service runs it with `-r`, so the modem's writes stay in memory and those partitions
are only read: Linux can never corrupt them, and the modem forgets anything it saved when the
phone reboots. Keep it that way. `rmtfs` then starts the modem. Check it with:

```sh
cat /sys/class/remoteproc/remoteproc1/state    # running
mmcli -L
```

## 14. Steam and x86 games (optional)

Steam and most PC games are x86 programs. [FEX](https://fex-emu.com) translates them to Arm64 as
they run, and the kernel hands x86 programs to it through `binfmt_misc`. Build it on the phone as
`alarm`, like the packages in step 8:

```sh
sudo pacman -S --needed clang lld llvm cmake
(cd ~/op9-pkgs/fex-emu && makepkg -si)
```

FEX needs an x86-64 root filesystem for the libraries x86 programs load. Fetch Ubuntu 24.04 as
`alarm` from a real login, over SSH or in the terminal. Under `su` it keeps root's directories and
fails to save its settings, and FEX then crashes.

```sh
cd ~ && FEXRootFSFetcher -y -x --distro-name=ubuntu --distro-version=24.04
FEXBash -c 'uname -m'     # x86_64
```

If FEX says the RootFS path is empty, write `~/.config/fex-emu/Config.json` with
`{"Config": {"RootFS": "Ubuntu_24_04"}}`.

Then Valve's Steam launcher. It goes into the x86 root filesystem, apart from its own folder, which
has to be a real one: FEX's overlay redirects file lookups but not changes of directory, and the
launcher starts with `cd /usr/lib/steam`. `steam-fex` from `rootfs/` starts it through FEX.

```sh
R=~/.local/share/fex-emu/RootFS/Ubuntu_24_04
curl -fsSLO https://repo.steampowered.com/steam/archive/stable/steam_latest.tar.gz
tar xzf steam_latest.tar.gz
make -C steam-launcher install PREFIX=/usr DESTDIR=$R
sudo cp -a $R/usr/lib/steam /usr/lib/
for s in 16 24 32 48 256; do
    install -Dm644 $R/usr/share/icons/hicolor/${s}x$s/apps/steam.png \
        ~/.local/share/icons/hicolor/${s}x$s/apps/steam.png
done
sed -e 's#/usr/bin/steam#/usr/local/bin/steam-fex#g' -e '/^PrefersNonDefaultGPU/d;/^X-KDE-RunOnDiscreteGpu/d' \
    $R/usr/share/applications/steam.desktop > ~/.local/share/applications/steam.desktop
```

Steam is then in the app grid. Its first start downloads the client, about 500 MB, and is the
heaviest part: its Chromium-based interface, emulated, runs for minutes on several cores. Closing
Steam's window leaves it running in the background, since Phosh has no tray to show it: quit it
with Steam → Exit. Most games need a controller, or a keyboard and mouse.

## 15. Everyday apps and codecs (optional)

These GNOME apps resize to the phone screen, so the same ones work in Phosh and in desktop mode:

```sh
sudo pacman -S --needed gnome-calculator iotas gnome-clocks gnome-contacts gnome-calendar \
    gnome-weather gnome-maps loupe showtime decibels gnome-text-editor file-roller resources
```

That's a calculator, notes (Iotas, Markdown, optional Nextcloud sync), alarms and timers,
contacts, calendar, weather, maps, image and video viewers, an audio file player, a text editor,
an archive manager and a system monitor. Weather and Maps find you through Location Services in
Settings. Clock alarms haven't been tested with the phone asleep.

Music and video in AAC (most `.m4a` files) and a few older formats need GStreamer's FFmpeg and
"ugly" plugins. Without them those files don't play:

```sh
sudo pacman -S --needed gst-libav gst-plugins-ugly
```

For desktop mode, an office suite and the usual GNOME desktop tools. LibreOffice is big and
cramped on the phone screen:

```sh
sudo pacman -S --needed libreoffice-fresh gnome-tweaks extension-manager gnome-shell-extensions \
    baobab gnome-disk-utility
```

For anything else, add Software with Flathub, which has Arm builds of most Linux apps:

```sh
sudo pacman -S --needed gnome-software flatpak
sudo flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

**Reboot after installing Flatpak for the first time.** Flatpak adds its app folders to the
session at login, so until then its apps are missing from the app grid. Restarting Phosh alone
shows them, but most won't open: they start through the session's D-Bus, which also only learns
about Flatpak at login.

Decibels plays one file at a time. For a music library, Gapless finds the music in `~/Music` by
itself and fits the phone screen; it's on Flathub, with AAC support of its own:

```sh
flatpak install flathub com.github.neithern.g4music
```

Google publishes Chrome for Arm64 Linux, and Flathub wraps it; the install downloads Google's own
build. It updates through Software or `flatpak update`, doesn't fit the phone screen as the GNOME
apps do, and decodes video in software, so Firefox stays the better browser on the phone:

```sh
flatpak install flathub com.google.Chrome
```

Claude Code's installer has a native Arm64 build and needs no Node. Run it as `alarm`, not with
`sudo`, then add `~/.local/bin` to your PATH and start `claude` in a new terminal to sign in:

```sh
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

## 16. Desktop mode (optional)

With desktop mode, plugging in a display offers to run full GNOME on it, with the phone screen as a
keyboard and trackpad (see [STATUS](STATUS.md)). The files in `rootfs/` start it by themselves;
it needs GNOME and the Python libraries its helpers use:

```sh
sudo pacman -S --needed gnome-shell gnome-session mutter libgudev libadwaita gtk4 python-gobject \
    python-cairo
```

Nothing needs enabling: `op9-desktop` starts with the session and asks when a display is
connected, and `op9-desktop.service` brings in `op9-desktop-input`. Without `python-cairo`, the
keyboard and trackpad still work but the phone screen stays dark. Only displays behind a USB-C to
HDMI or DisplayPort adapter work for now; docks and MST hubs don't.

## How this phone got here

The phone first ran Linux from a `linux` logical partition inside `super`, was built up over USB,
and was later copied block by block to `userdata`. The initramfs can still fall back to that
layout if `/etc/op9-linux.extents` exists. Building the filesystem on a PC, as in steps 5 and 6,
is simpler but hasn't been run on a real phone, so please report what happens.
