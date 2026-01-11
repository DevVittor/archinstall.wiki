![ArchLinux](https://i.imgur.com/Liy2O6W.jpeg)

# Installing Arch Linux in 2026 (step-by-step)

There won’t be a more important soft skill to learn in 2026 than Bash.
An excellent way to evolve your skills is to download and install Arch Linux, which is the best option in terms of optimization, customization, and compatibility.\
With the commands below, you will be able to install Arch Linux without using the `archinstall` command.

## Download the Arch Linux ISO

| **Brazilian** servers to download the `.iso`:

* [c3sl.ufpr.br](https://archlinux.c3sl.ufpr.br/iso/2025.12.01/)
* [cicku.me](https://br.mirrors.cicku.me/archlinux/iso/2025.12.01/)
* [ufscar.br](https://mirror.ufscar.br/archlinux/iso/2025.12.01/)
* [unicamp.br](https://mirrors.ic.unicamp.br/archlinux/iso/2025.12.01/)

## Basic commands used during mounting

| Command   | Function                                                             |
| --------- | -------------------------------------------------------------------- |
| ls        | Lists files and directories in the current directory                 |
| cd        | Changes the current directory                                        |
| lsblk     | Lists block devices (disks, SSDs, partitions) and mount points       |
| mount     | Mounts a filesystem to a directory                                   |
| rm -rf    | Forcefully and recursively removes files and directories             |
| mkdir     | Creates directories                                                  |
| cat       | Displays the contents of text files or concatenates files            |
| systemctl | Manages systemd services (start, stop, enable at boot)               |
| echo      | Prints text to the terminal or writes text to files with redirection |
| shutdown  | Shuts down or restarts the system                                    |
| exit      | Ends the current shell session                                       |

## Increase terminal font size

```bash
setfont ter-132b
```

## Set the keyboard to ABNT-2

```bash
loadkeys br-abnt2
```

Result:

![loadkeys](https://i.imgur.com/3F9b8g7.jpeg)

## Testing internet connection (wired)

```bash
ping -c 3 archlinux.org
```

![Ping](https://i.imgur.com/NLjfR3u.jpeg)

> If you are using Wi-Fi, look up additional instructions.

## Check if the system booted in EFI mode

```bash
ls /sys/firmware/efi
```

![efi path](https://i.imgur.com/cCcRCVd.jpeg)

> If the directory does not exist, the system was booted incorrectly.

## Listing all HDDs/SSDs on the machine

```bash
lsblk
```

Result:

![Terminal result](https://i.imgur.com/q3pmKFp.jpeg)

## Select the device where Arch Linux will be installed

```bash
cfdisk /dev/sda
```

> When asked to choose the partition table type, select `gpt`.

![label type](https://i.imgur.com/PwGzN8Z.jpeg)

* First partition: `256m`
* Second partition: `10g`
* Third partition: `15g`
* Fourth partition: use the remaining space

![sda](https://i.imgur.com/UEs6R34.jpeg)

> Megabytes are represented by `m` and gigabytes by `g`.

After that, just select `Write`, type `yes`, and then choose `Quit`.

## Partitions

There will be 4 partitions:

* 1st: `256m`, type `EFI System`
* 2nd: `20g`, type `Linux filesystem`
* 3rd: `25g`, type `Linux filesystem`
* 4th: remaining space, type `Linux swap`

Then select `Write`, type `yes`, and click `Quit`.

```bash
lsblk
```

Result:

![lsblk result](https://i.imgur.com/4flAJhi.jpeg)

This command displays a clear, hierarchical (tree-like) view of your storage devices, such as:

* Hard drives (HDDs/SSDs)
* Partitions
* Logical volumes (LVM)
* CD/DVD devices (ROMs)
* USB drives and other removable media

## 📂 Formatting partitions

```bash
mkfs.fat -F32 /dev/sda1
```

Result:

![mkfs.fat sda1](https://i.imgur.com/nWZlpYH.jpeg)

```bash
mkfs.ext4 /dev/sda2
```

Result:

![mkfs.ext4 sda2](https://i.imgur.com/Ixlg3x8.jpeg)

```bash
mkfs.ext4 /dev/sda3
```

Result:

![mkfs.ext4 sda3](https://i.imgur.com/oI4lxHI.jpeg)

```bash
mkswap /dev/sda4
```

Result:

![mkswap sda4](https://i.imgur.com/qlgH9kg.jpeg)

## 📌 Mounting partitions

```bash
mount /dev/sda2 /mnt
```

```bash
mkdir /mnt/home
```

```bash
mkdir /mnt/boot
```

```bash
mkdir /mnt/boot/efi
```

```bash
ls /mnt
```

Result:

![ls mnt](https://i.imgur.com/5OWliSf.jpeg)

```bash
mount /dev/sda3 /mnt/home
```

```bash
mount /dev/sda1 /mnt/boot/efi
```

```bash
swapon /dev/sda4
```

## 🚀 Base system installation

```bash
lsblk
```

Result:

![lsblk mount](https://i.imgur.com/gdwJlYd.jpeg)

```bash
pacman -Sy
```

```bash
pacman -S reflector
```

```bash
reflector --country Brazil --latest 20 --sort rate --verbose --save /etc/pacman.d/mirrorlist
```

Result:

![reflector](https://i.imgur.com/qbF3VcS.jpeg)

```bash
nano /etc/pacman.d/mirrorlist
```

Result:

![pacman list](https://i.imgur.com/SOkHGbF.jpeg)

```bash
pacstrap /mnt base base-devel linux linux-headers linux-firmware nano vim
```

## 🧾 Generate fstab

```bash
genfstab /mnt
```

Result:

![genfstab mnt](https://i.imgur.com/ySQlPvD.jpeg)

```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

```bash
cat /mnt/etc/fstab
```

Result:

![cat fstab](https://i.imgur.com/xmOceux.jpeg)

> Make sure this information was written correctly.

```bash
ls /mnt
```

Result:

![ls mnt](https://i.imgur.com/O6aepLJ.jpeg)

## 🔐 Enter the installed system

```bash
arch-chroot /mnt
```

Result:

![arch chroot](https://i.imgur.com/ZIAafi0.jpeg)

```bash
nano /etc/pacman.conf
```

![pacman conf](https://i.imgur.com/tIcIQzJ.jpeg)

Remove the comments from `Color`, increase `ParallelDownloads` from 5 to 10,
and inside `[multilib]` remove the comment from `Include`. Save and exit.

Result:

![multilib](https://i.imgur.com/ir81VeT.jpeg)

## 🕒 Timezone

```bash
ln -sf /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime
```

```bash
hwclock --systohc
```

```bash
timedatectl set-ntp true
```

```bash
date
```

Result:

![date](https://i.imgur.com/qzHwXH5.jpeg)

## 🌍 Language

```bash
nano /etc/locale.gen
```

Result:

![locale gen](https://i.imgur.com/BPzPFcP.jpeg)

> Select the language you want for your system. I chose `pt_BR.UTF-8 UTF-8`.

```bash
locale-gen
```

Result:

![locale gen](https://i.imgur.com/qbY8EW8.jpeg)

```bash
echo "LANG=pt_BR.UTF-8" >> /etc/locale.conf
```

Verify:

```bash
nano /etc/locale.conf
```

Result:

![locale.conf](https://i.imgur.com/xBbBCss.jpeg)

## ⌨️ Keyboard

```bash
echo "KEYMAP=br-abnt2" >> /etc/vconsole.conf
```

Verify:

```bash
nano /etc/vconsole.conf
```

Result:

![vconsole](https://i.imgur.com/imrw9yr.jpeg)

## 🖥️ Hostname

```bash
echo "archlinux" >> /etc/hostname
```

Verify:

```bash
nano /etc/hostname
```

Result:

![hostname](https://i.imgur.com/jln1Wt7.jpeg)

```bash
nano /etc/hosts
```

Result:

![hosts](https://i.imgur.com/nDtyUGV.jpeg)

## 🔑 Users and permissions

```bash
passwd
```

Result:

![passwd](https://i.imgur.com/rA5Rtls.jpeg)

## Be very careful when editing this file, as it can break the entire system

```bash
nano /etc/sudoers
```

Result:

![sudoers](https://i.imgur.com/1WOONkR.jpeg)

> Remove the comment only from `%wheel ALL=(ALL:ALL) ALL`.

## Choosing a username

```bash
useradd -mG wheel (choose a username)
```

## Creating the user password

```bash
passwd (username)
```

Result:

![passwd user](https://i.imgur.com/DHPYMQ6.jpeg)

## 🧰 Bootloader and network

| Package        | Description                                                             |
| -------------- | ----------------------------------------------------------------------- |
| dosfstools     | Tools to create and check FAT filesystems (FAT16/FAT32), mainly for EFI |
| mtools         | Tools to access and manipulate FAT filesystems without mounting them    |
| os-prober      | Detects other operating systems to add them automatically to GRUB       |
| networkmanager | Manages network connections (Wi-Fi, Ethernet, VPN)                      |
| grub           | GRand Unified Bootloader, responsible for booting the OS                |
| efibootmgr     | Tool to manage UEFI boot entries directly from firmware                 |

```bash
pacman -S dosfstools mtools os-prober networkmanager grub efibootmgr
```

> Pay close attention when typing these commands. Any error may require reinstalling everything.

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=archlinux --recheck
```

Result:

![grub install](https://i.imgur.com/0cHNMYr.jpeg)

## If you are doing a dual boot with Windows

```bash
nano /etc/default/grub
```

Result:

![grub disable](https://i.imgur.com/brcTzoq.jpeg)

> Uncomment the line `GRUB_DISABLE_OS_PROBER=false`.

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

Result:

![grub mkconfig](https://i.imgur.com/UHs9Hz1.jpeg)

```bash
systemctl enable NetworkManager
```

Result:

![systemctl NetworkManager](https://i.imgur.com/veGkxOV.jpeg)

## 🔄 Final steps

```bash
exit
```

Result:

![exit terminal](https://i.imgur.com/9a9ElW3.jpeg)

```bash
shutdown -r now
```

🎉 **Arch Linux installed successfully!**
Now you have a clean, fast system that is fully under your control.
However, you still need to follow another guide to install a window manager or desktop environment such as [KDE Plasma](https://github.com/DevVittor/archinstall/blob/branch/KdePlasma.md) or [Hyprland](https://github.com/DevVittor/archinstall/blob/branch/Hyprland.md).