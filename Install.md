# Installing `btrfs`, etc.
A guide, mainly for myself, to creating and maintaining `NixOS` `btrfs` my systems. Optionally (and mainly) using exclusively opt-in state.
> ⚠️ **DRAFT**

Check out the following awesome resources that are better at explaining it that this:
- [Gentoo Quick Installation Checklist](https://wiki.gentoo.org/wiki/Quick_Installation_Checklist) is useful for partitioning
- [Encypted Btrfs Root with Opt-in State on NixOS](https://mt-caret.github.io/blog/posts/2020-06-29-optin-state.html) is what I will steal from
- [Beginners Guide to Installing Nixos using ZFS](https://github.com/bhougland18/nixos_config) is similar, but using `ZFS` not `btrfs`

These instructions will assume that you want **EVERY STORAGE DEVICE TO BE COMPLETELY WIPED CLEAN**. So please back up your data 🙂

# Partitioning
First we need to identify if we are running a BIOS or a UEFI. 

> ⚠️ **This is dependent on your motherboard.** You might benefit from doing your own research on your own hardware.

The following are hacky ways of detecting if you are running a BIOS or UEFI.

## From Linux
Run `sudo ls /sys/firmware/efi`. If it can find anything then you are running a UEFI. Otherwise, if it says something like `ls: cannot access '/sys/firmware/efi': No such file or directory` then you are running a BIOS.

| Output of `sudo ls /sys/firmware/efi` | What you're running |
| - | - |
| `ls: cannot access '/sys/firmware/efi': No such file or directory` or similar | BIOS |
| it found any amount of files | UEFI |

## From Windows
Open `System Information`. Either search for it or launch it with the shortcut `Windows+R` and run `msinfo32.exe`. Under system summary, `BIOS Mode` could be one of two things.
| What BIOS Mode reports | What you're running
| - | - |
| Legacy | BIOS |
| EFI | UEFI |

## Get a NixOS ISO
Download one of the [NixOS ISOs](https://nixos.org/download.html). I would recommend one of the Graphical ISOs (GNOME or KDE, not minimal). No matter what ISO you download it will be completely overwritten by your NixOS Configuration. So by using one with a graphical environment you can still copy/paste and can use a web browser while you're trying to install. Burn it to a USB flash drive or a CD if you're weird.

> TODO: explain how to burn an ISO to a flash drive?

## Finding devices
Run `lsblk -o NAME,TYPE,SIZE,MODEL` to see what storage devices are attached to your system. Here are some common types that you should be looking for when selecting the device to use.
| TYPE column | description |
| - | - |
| `disk` | ✅ be aware we will be erasing all partitions connected to it if it has any |
| `part` | ❌ an existing partition |
| `loop` | ❌ this is probably your usb drive |
| `rom` | ❌ this is your cd drive |

When refering to the device use  `/dev/NAME` where `NAME` is whatever is in the `NAME` column of the output of the `lsblk` command. For the examples I will be using `/dev/sda` but it could be something like `/dev/nvme0n1`.

## GPT
It's possible that your drive is still using an MBR (Master Boot Record) instead of the newfangled GPT (GUID Partition Table, [also I don't really know how newfangled it is...](https://en.wikipedia.org/wiki/GUID_Partition_Table#History)) even if you're are using a UEFI. Since we are completely wiping all drives we can switch to the much better GPT regardless. Consult the [Gentoo Quick Installation Checklist](https://wiki.gentoo.org/wiki/Quick_Installation_Checklist) if you really feel like formatting using technology from the 1980s.

## Partitioning scheme
- Some kind of a boot partition (`128MiB`)
- Partition table (MBR/GPT) launchpad (not the technical term)
- NO swap partition. Swap files are easier to resize if your system RAM changes and are fine with `btrfs` since linux kernel 5.0
- The rest goes to the root partition

## BIOS/GPT
If you are running a BIOS then follow these steps. Otherwise skip this section

We will make 4 partitions
- BIOS boot partition, `2MiB`
- Boot partition mounted to `/boot`, `128MiB` `ext4`
- Root `btrfs` partition

```
    +------------------+
+-- | BIOS boot 2MiB   |  /dev/sda1
|   +------------------+
|
|   +------------------+
+-- | BOOT      128MiB |  /dev/sda2
|   +------------------+
|
|   +------------------+
+-- | btrfs     ∞ GiB  |  /dev/sda3
    +------------------+
```

```sh
# Remove all partitions from our selected drive
sgdisk --zap-all /dev/sda

# Create BIOS boot partition, the "jumping off point" from your motherboard to our drive. Will become /dev/sda1
sgdisk -n 0:0:+2MiB -t 0:ef02 /dev/sda

# Create boot partition (where GRUB will live). Will become /dev/sda2
sgdisk -n 0:0:+128MiB -c 0:bootloader /dev/sda

# Create root partition using the rest of the drive. Will become /dev/sda3
sgdisk -n 0:0:0 /dev/sda

# Format the boot partition
mkfs.ext4 /dev/sda2
```

## UEFI/GPT
> TODO: partitioning instructions for UEFI/GPT

# Encryption
It's highly recommended that you encrypt your whole disk. Here, we will only encrypt the root partition, and not the boot partition.

> TODO: encrypted boot partition

```sh
# Create your key/password
cryptsetup luksFormat /dev/sda3
cryptsetup open /dev/sda3 enc

# Now that we mapped the encrypted filesystem we can format with btrfs
mkfs.btrfs /dev/mapper/enc
```

We will from now on be refering to the encrypted device as `/dev/mapper/enc`. If you didn't encrypt then it will still be `/dev/sda3`.

# `btrfs`, swap file, multiple drives
> TODO: multiple drives

This is what our `btrfs` partition will look like
```
...
|
|   +------------------+
+-- | btrfs     ∞ GiB  |  /dev/mapper/enc (which, by the way is your encrypted /dev/sda3)
    +-------+----------+
            |
   +--------+------
     
```

## Commands
```sh
# Mount filesystem to /mnt
mount -t btrfs /dev/mapper/enc /mnt

# Create subolumes
btrfs subvolume create /mnt/root
btrfs subvolume create /mnt/home
btrfs subvolume create /mnt/nix
btrfs subvolume create /mnt/persist
btrfs subvolume create /mnt/log
btrfs subvolume create /mnt/swap

# We then take an empty *readonly* snapshot of the root subvolume,
# which we'll eventually rollback to on every boot.
btrfs subvolume snapshot -r /mnt/root /mnt/root-blank

umount /mnt
```

# Swap file


# Full command listings
Everything here should be run as root. Use `sudo -i` to switch to a root terminal so you don't have to prepend every command with `sudo`.
```sh
# test
```

# Opt-in state

# Docker

# Multiple drives