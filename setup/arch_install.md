## Install Arch Linux (minimal) :relaxed:

## Manual installation without archinstall script

### After boot from USB

-   Connect to Wifi

```bash
iwctl device list
iwctl station wlan0 scan
iwctl station wlan0 get-networks
iwctl station wlan0 connect "your wifi name"
```

-   Check internet connection

```bash
ping archlinux.org
```

### Partition the disks

-   List all the disk and partitions on your system

```bash
lsblk
```

-   Partition the disk with `cfdisk`

```bash
cfdisk /dev/sdX
```

> Change sdX to your disk name. If `cfdisk` asks for a label type, choose `gpt`.

> Create the following partitions:
>
> -   EFI system partition: 1 GB, type `EFI System`<br>
> -   SWAP partition: 4 GB (equal to your RAM), type `Linux swap`<br>
> -   Root partition: 25 GB minimum, type `Linux filesystem`

> In `cfdisk`, use `New` to create a partition, `Type` to set its type, then `Write` and `Quit` to save the changes.

> [!WARNING]<br>
> If you are dual booting with an existing OS (e.g. Windows), **do not** format or recreate its existing EFI partition — reuse it. Formatting it removes the other OS's bootloader.

-   Format the partition

```bash
mkfs.fat -F 32 /dev/sdX1
mkswap /dev/sdX2
mkfs.ext4 /dev/sdX3
```

-   Mount the partition

```bash
mount /dev/sdX3 /mnt
mount --mkdir /dev/sdX1 /mnt/boot
swapon /dev/sdX2
```

### Install Arch Linux

```bash
pacstrap -K /mnt base linux linux-firmware
```

-   After installation of the base system

```bash
genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot /mnt
```

-   Install the packages needed for booting and basic setup (still inside the chroot)

```bash
pacman -S --needed networkmanager grub efibootmgr nano sudo
pacman -S intel-ucode   # use amd-ucode instead on an AMD CPU
```

> [!NOTE]<br>
> For dual boot, install `os-prober` and enable it **before** running `grub-mkconfig`:
>
> ```bash
> pacman -S os-prober
> echo 'GRUB_DISABLE_OS_PROBER=false' >> /etc/default/grub
> ```

> The EFI system partition is already mounted at `/boot` (from the mount step above), so GRUB's EFI files go directly there.

```bash
grub-install --target=x86_64-efi --bootloader-id=GRUB --efi-directory=/boot

grub-mkconfig -o /boot/grub/grub.cfg
```

-   Enable NetworkManager auto start

```bash
systemctl enable NetworkManager
```

-   Set timezone

```bash
ln -sf /usr/share/zoneinfo/Asia/Ho_Chi_Minh /etc/localtime
hwclock --systohc
```

> Change Asia/Ho_Chi_Minh to your timezone

> [!NOTE]<br>
> For dual boot with Windows: Windows expects the hardware clock in local time. Either set `RealTimeIsUniversal` in the Windows registry, or use `hwclock --systohc --localtime` here.

-   Set root password

```bash
passwd
```

-   Add user and set password

```bash
useradd -m -G wheel your_username
passwd your_username
```
```bash
EDITOR=nano visudo
```

> Uncomment the line<br>
> ``` %wheel ALL=(ALL) ALL ```<br>
> to allow members of the wheel group to execute any command.

-   Setup locale

```bash
sed -i 's/^#en_US\.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
locale-gen
```

-   Setup hostname

```bash
echo "arch" > /etc/hostname
```

> Change arch to your hostname

### Reboot

```bash
exit
swapoff /dev/sdX2
umount -R /mnt
reboot
```

> Remove the installation USB when the system restarts.

### Desktop environments

- [Desktop Environment](https://wiki.archlinux.org/title/Desktop_environment)

## Done :dizzy_face:

[Arch Linux Wiki](https://wiki.archlinux.org/title/Installation_guide)
