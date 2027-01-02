# Chapter 1: Welcome to Omarchy!

Omarchy is an [omakase](https://manuals.omamix.org/3/omacom/76/omakase-computing) Linux distribution based on [Arch](https://archlinux.org/), the tiling window manager [Hyprland](https://hypr.land/) (windows arrange themselves side by side instead of overlapping), and the desktop construction-kit [Quickshell](https://quickshell.org/). It ships with everything a modern, savvy computer user needs to be productive immediately. From [Neovim](https://neovim.io/) (btw) to Google Chrome, [Obsidian](https://obsidian.md/) to LibreOffice, and [Hype](https://github.com/omacom/hype) to [Monologue](https://github.com/omacom/monologue). Hell, even a retro Winamp-style music player is there!

This isn't just a grab bag of preinstalled packages, though. It's a complete system designed with both aesthetics and productivity in mind. Because a _beautiful_ system is a _motivating_ system, and productivity has always been [downstream from motivation](https://world.hey.com/dhh/beautiful-motivations-6fef7c73). There's zero bloat here: Just everything I use.

It's true that developing an eye for the beauty of a system that's heavy on TUIs (apps that run inside the terminal), theme-delighted, and tiling-window-managed like Omarchy can be an acquired taste. But that's why you're here, isn't it? To experience something a little outside of your comfort zone? To embark on a little bit of an adventure into a new way of working with computers? I hope so.

Omarchy isn't like Windows and it's not like macOS either. It's not trying to be as familiar as possible. It's trying to be beautiful and _better_. Embrace the Linux-ness of it all. Manually editing some config files, sure. Heavy on the terminal, definitely.

Let's get started with the basics.

# Chapter 2: Installing Omarchy

On an Apple Silicon Mac, you install from macOS instead, with no ISO or USB stick. See [Omarchy for Apple Silicon](#omarchy-for-apple-silicon).

On other supported machines, Omarchy installs from a USB stick in as little as a few seconds on the fastest modern machines and no more than 30 seconds even on an older computer. The installation is always fully encrypted, and a full-disk install wipes the selected drive, so be sure to take a backup before using an existing one!

1. [Download the Omarchy ISO](https://omarchy.org/) for your machine (see [which ISO](#which-iso) below).
2. Put it on a USB stick. Use [Rufus](https://rufus.ie/) on Windows, [balenaEtcher](https://etcher.balena.io/) on Mac, or [caligula](https://github.com/ifd3f/caligula) on Linux.
3. Turn off **Secure Boot** in your UEFI settings (the firmware screen older PCs call the BIOS), but leave **TPM 2.0** on. Omarchy supports Secure Boot, but the USB stick itself can't start with it on yet, so you [set it up](#secure-boot) once Omarchy is installed.
4. Boot off the stick.
5. Answer the configuration questions, and confirm them like this:



6. Select a drive for your installation, and sit back and watch the installation show go.



Now you're ready to Omarchy!

Not ready to install? Press `Space` on the installer's welcome screen to try the full Omarchy desktop without touching your disks. Your machine's hardware and drivers are set up for the session, so you can test Wi-Fi, sound, themes, and apps for real.

### Which ISO

There are three ISOs, so pick the one for your machine:

- **x86** for PCs with an Intel or AMD processor.
- **ARM** for the NVIDIA DGX Spark, RTX Spark laptops from ASUS and Dell, and the Raspberry Pi 4.
- **Snapdragon** for laptops with a Qualcomm Snapdragon processor.

In mainland China, download the China edition's ISOs from [omarchy.cn](https://omarchy.cn/) instead.

### Full disk or dual boot

The installer offers two kinds of install:

- A **full-disk install** takes over the entire drive and wipes it.
- A **free-space install** puts Omarchy in the unallocated space on a drive. That's how you dual boot alongside Windows or another OS. You'll need to turn off BitLocker in Windows first. See [dual-boot install](#chapter-4-dual-boot-with-windows).

### Use a wired or 2.4ghz keyboard!

The full-disk encryption won't allow you to enter the password from a Bluetooth keyboard at startup, just like you can't use a Bluetooth keyboard to enter the BIOS on a PC. You'll need a keyboard that either uses a 2.4ghz dongle or a cable (which is much nicer for latency anyway!). I personally love the [Lofree Flow84](https://www.lofree.co/products/lofree-flow-the-smoothest-mechanical-keyboard)!

### Installing for another owner

If you're setting up a machine for someone else (a family member, a new employee, a buyer), you shouldn't be answering the personal questions on their behalf. Hit `Ctrl + C` on the very first screen of the installer (the keyboard selection), and Omarchy will offer to prepare the machine for another owner instead.

The system installs right away, but all the personal setup (keyboard layout, username, password) is deferred until the machine boots for the first time. The drive is still encrypted, and the password the new owner picks on that first boot becomes the encryption password too.

A machine you've already been using can be handed over without a reinstall too. See [resetting the computer](#chapter-49-security).

### Unattended installs

The ISO can also install completely on its own, with no keyboard and no wizard, when it's handed its configuration on a second drive. That's the way to treat Omarchy as a base image for VMs and fleet machines. See [unattended installs](#chapter-6-unattended-installs).

### Encryption

There's no option to install without encryption. It's the safe, responsible choice for any computer that can possibly be lost or stolen. You don't want anyone with access to your hardware to be able to get your data!

For a machine that has to boot with nobody there to type the disk password, like a remote machine or one you've handed to an agent, turn on [Passwordless login](#passwordless-login) instead.

### Help if you're stuck

If you get stuck, you can usually find someone willing to help in the _#omarchy-help_ channel on [the community Discord](https://omarchy.org/discord).

# Chapter 3: Supported Hardware & Virtual Machines

On a PC with an Intel or AMD processor, you install Omarchy with the x86 ISO as described in [Installing Omarchy](#chapter-2-installing-omarchy). This chapter covers everything else: the ARM machines and Macs Omarchy supports, and how to try it in a virtual machine.

## Supported machines

| Machine | How to install | Notes |
| --- | --- | --- |
| Apple Silicon Macs (M1, M2, M3, and the MacBook Neo) | From macOS, next to macOS | See [Omarchy for Apple Silicon](#omarchy-for-apple-silicon) |
| Intel Macs | x86 ISO | Replaces macOS. See [Intel Macs](#intel-macs) |
| NVIDIA RTX Spark laptops | ARM ISO | See [below](#nvidia-rtx-spark-laptops) |
| NVIDIA DGX Spark | ARM ISO | See [below](#nvidia-dgx-spark) |
| Snapdragon laptops | Snapdragon ISO | See [below](#snapdragon-laptops) |
| Raspberry Pi 4 Model B | ARM ISO | Bluetooth and displays up to 1440p |

### NVIDIA RTX Spark laptops

The ASUS ProArt P14 and the Dell XPS 16 Creator Edition are fully supported. Install with the ARM ISO, as in [Installing Omarchy](#chapter-2-installing-omarchy). We're working on getting the RTX Spark machines from MSI, Lenovo, and HP certified soon too.

Update the laptop's firmware first: on pre-release firmware the NVIDIA GPU can't start, and the desktop is drawn by the processor instead.

### NVIDIA DGX Spark

The DGX Spark runs the full Omarchy desktop, so it can be your everyday computer as well as a box for [local models](#local-models). Install with the ARM ISO. Suspend and hibernation are turned off on this machine, see [power, sleep and hibernation](#nvidia-dgx-spark-and-other-gb10-machines).

### Snapdragon laptops

Install with the Snapdragon ISO. Omarchy installs the sound, battery, and graphics firmware for your model, so it works even on a machine that never had Windows on it.

The flagship picks are the **ASUS Zenbook A14** and **Zenbook A16**, and the **Lenovo Yoga Slim 7x**. All verified models:

| Generation | Models |
| --- | --- |
| Snapdragon X2 | Acer Swift Spin 14 AI; Anduril BlueChip; ASUS Zenbook A14 (UX3407NA) and Zenbook A16; HP OmniBook Ultra 14 and OmniBook X 14 (14-kr1); Lenovo ThinkPad T14s Gen 7, Yoga Slim 7x Gen 11 (14Q8Y11), and IdeaPad Slim 5 (15Q8Y11); Microsoft Surface Laptop 8 (13.8" and 15") and Surface Pro 12th Edition |
| Snapdragon X | Acer Aspire 16 AI; ASUS Zenbook A14 (UX3407QA/RA), Zenbook 14 (UX3480QA), Vivobook S 14, S 15, and S 16, and ProArt PZ13; Dell XPS 13 9345 (including Googlebook) and Inspiron 14 5441; HP OmniBook X 14 (14-fe0), OmniBook 5, and OmniBook 3 (14-hz0 and 16-bz0); Lenovo Yoga Slim 7x (Gen 9, 14Q8X9), ThinkPad T14s Gen 6, IdeaPad Slim 5x, and IdeaCentre Mini; Microsoft Surface Laptop 7 (13.8" and 15"), Surface Pro 11, and Surface Pro 12-inch; Samsung Galaxy Book4 Edge 14" and 16" |
| Snapdragon 7c+ | HP OmniBook 3 (16-ct0) |

See [Are We ARM Yet?](https://arewearmyet.com/) for more.

### Raspberry Pi 4

The Raspberry Pi 4 Model B runs Omarchy from the ARM ISO, with Bluetooth and displays up to 1440p.

## Virtual machines

A virtual machine (VM) lets you try Omarchy inside the operating system you already run, without installing anything to your disk.

| Where | How |
| --- | --- |
| Apple Silicon Mac | [Try Omarchy](https://github.com/omacom/try-omarchy) runs Omarchy in a virtual machine on any Apple Silicon Mac with macOS 15 or newer, with nothing to partition or install beside macOS |
| VirtualBox | [You can run Omarchy inside that too](https://github.com/omacom/omarchy/discussions/176), but performance probably won't be great |
| VMware Workstation on Windows 11 | [Omarchy has been set up inside of that as well](https://github.com/omacom/omarchy/discussions/572) |

Already on Omarchy? Omamox runs more Omarchy machines inside it, which is handy for trying something out or giving an agent a computer of its own. Install it with `omarchy pkg add omamox`, then run `omarchy vm open`.

You can also try Omarchy on a real PC without installing it: press `Space` on the installer's welcome screen, as described in [Installing Omarchy](#chapter-2-installing-omarchy).

## Something else!

If you're trying to get Omarchy running on a configuration that isn't covered here, join the #omarchy-on-other channel on [the community Discord](https://discord.gg/tXFUdasqhY).

# Chapter 4: Dual Boot with Windows

You can install Omarchy next to Windows (or another OS) on the same drive, and choose between them when the computer starts. Omarchy only needs unallocated space, which you make by shrinking Windows. The Omarchy side is encrypted exactly like a full-drive install, with LUKS, the standard Linux disk encryption.

The whole thing is four steps:

1. Turn off [BitLocker](#bitlocker) in Windows, if it's on.
2. [Make space](#making-space-on-windows) by shrinking the Windows partition.
3. [Install Omarchy](#installing-omarchy) into the free space.
4. [Choose your OS](#choosing-your-os-at-boot) at boot.

Back up anything you can't afford to lose before you start. Resizing partitions is routine, but it's still surgery on your drive.

## BitLocker

BitLocker is Windows' disk encryption, and the Omarchy installer stops if the disk still uses it. So turn it off first:

1. In Windows, turn off BitLocker for every drive on that disk in **Control Panel > BitLocker Drive Encryption**, or turn off **Settings > Privacy & security > Device encryption**.
2. Wait until it's done decrypting before you shrink the volume.

Suspending BitLocker isn't enough here. (Suspending is what you do before [setting up Secure Boot](#windows-and-bitlocker), which is a different job.)



## Making Space on Windows

1. Type `disk management` in the Start menu and select the option for **Create and format hard disk partitions**.



2. Right-click the Windows partition and choose **Shrink Volume**.



3. Input the amount you'd like to shrink the volume by. This will be the size of your future Omarchy install, including its boot partition.



When you're finished, you should see something like this, where the 50GB section is where Omarchy will be installed in this example.



## Installing Omarchy

Boot the Omarchy USB stick and go through the installer as in [Installing Omarchy](#chapter-2-installing-omarchy). The only difference comes after you select your disk: you're given the option of **Free space install**. Select it to keep the installer from wiping the full disk.



Confirm that everything looks good and wait for the install to finish like normal.



## Choosing your OS at boot

How you pick between Omarchy and Windows depends on your bootloader, the small program that starts the operating system. Run `omarchy boot backend` to see which one you have:

| It prints | How to get to Windows |
| --- | --- |
| `systemd-boot` | Windows shows up in the boot menu by itself. If the menu doesn't appear, hold `Space` while the computer starts. If Windows isn't listed, pick Windows Boot Manager from your computer's own boot menu instead. |
| `limine` | Run `limine-scan` to add Windows to the menu. Press any key as soon as Limine starts to open the menu. |

## Turning BitLocker back on

If you turn BitLocker back on later, start Windows from your computer's own boot menu rather than Omarchy's. Started from Omarchy's menu, Windows asks for its BitLocker recovery key.

And if you set up Secure Boot afterwards, [suspend BitLocker](#windows-and-bitlocker) before you do.

## Reinstalling Windows

If this computer shipped with Windows, its product key is stored in the firmware. Run `omarchy windows key` to print it, so you can activate Windows again if you ever reinstall it on this machine.

# Chapter 5: Mac Support

Omarchy runs on both kinds of Mac, but the two installs have little in common:

- **[Apple Silicon Macs](#omarchy-for-apple-silicon)** (M1, M2, M3 and the MacBook Neo) install from macOS, and Omarchy lives next to macOS.
- **[Intel Macs](#intel-macs)** install from a USB stick like a PC, and Omarchy replaces macOS.

Got a notice about Omarchy Mac? Go to [Coming from Omarchy Mac](#coming-from-omarchy-mac).

## Omarchy for Apple Silicon

Omarchy for Apple Silicon is an official Omacom solution. It installs next to macOS, and you choose between the two when your Mac starts.

It runs on these Macs:

| Mac | Chips |
| --- | --- |
| MacBook Air | M1, M2, M3 |
| MacBook Pro | M1, M1 Pro, M1 Max, M2, M2 Pro, M2 Max, M3, M3 Pro, M3 Max |
| MacBook Neo | A18 Pro |
| Mac mini | M1, M2, M2 Pro |
| Mac Studio | M1 Max, M1 Ultra, M2 Max, M2 Ultra |
| iMac | M1, M3 |
| Mac Pro | M2 Ultra |

M4 and newer Macs aren't supported yet. M4 support is in testing on the edge channel and comes next. The installer checks your Mac before it changes anything.

On any Apple Silicon Mac, including M4 and newer, you can run Omarchy in a virtual machine with [Try Omarchy](https://github.com/omacom/try-omarchy).

### What you need

- macOS 15 Sequoia or later, and an administrator account
- Free disk space for Omarchy. The installer suggests a size and lets you change it.
- A backup of your Mac, power, and an internet connection. The install downloads several gigabytes.

### Installing

You install from macOS. macOS stays on the disk and no USB drive is needed.

1. Get the Omarchy Installer. Either install it with [Homebrew](https://brew.sh):

   ```sh
   brew install omacom/mac/omarchy
   ```

   Or download it from [omarchy.org](https://omarchy.org/#install) and open it.

2. Run the installer. It checks your Mac, shows you the plan, and makes room for Omarchy by shrinking the macOS partition.
3. When the first stage is done, finish setup in macOS Recovery, as the installer walks you through: shut down, hold the power button until "Loading startup options" appears, choose Omarchy, and follow the steps.
4. On first boot, pick the password that encrypts Omarchy's disk. There's no recovery key: if you forget the password, your Omarchy files can't be recovered.

### Switching between Omarchy and macOS

Shut down, then hold the power button until the startup options appear and choose one.

### Good to know

- On M1 and M2 MacBooks, wake from sleep by opening the lid or pressing the power button.
- New installs start on the edge [channel](#four-channels). There's a stable channel like on every other Omarchy machine: switch under _Update > Channel_ in the Omarchy menu.
- Hibernation and Secure Boot aren't available on Apple Silicon Macs.
- Questions or problems: ask in the [Discord](https://discord.gg/tXFUdasqhY).

The [installer's README](https://github.com/omacom/omarchy-mac-installer#readme) covers release channels, updating the installer and removing Omarchy.

## Intel Macs

In a simple test, a 2019 MacBook Pro gained 36% in performance just by installing Omarchy.



On an Intel Mac, Omarchy has to be the **only** OS installed. During the installation, the drive is wiped and macOS will no longer be bootable. You can still restore macOS later via Internet Recovery if you'd like.

### Installing on an Intel Mac

Read [Installing Omarchy](#chapter-2-installing-omarchy) first and have your USB stick with the x86 ISO ready. Then there are two Mac-specific parts: letting the Mac boot from USB, and starting from the stick.

#### 1. Disable Secure Boot

Apple's Secure Boot has to be off to boot both the USB stick and Omarchy itself:

1. Turn off your Mac.
2. Turn it on and _immediately_ press and hold `Cmd + R` until you see the loading screen appear.
3. Select your user and enter your password if prompted.
4. Once in the recovery screen, choose _Utilities > Startup Security Utility_ from the menu bar.
5. Enter your password when prompted to authenticate.
6. Choose **No Security** from the Secure Boot options.
7. Choose **Allow booting from external or removable media** from the External Boot options.

#### 2. Start the installation

1. Insert the USB stick.
2. Restart your Mac and _immediately_ press and hold `Option` until you see a screen of boot devices.
3. Select the orange EFI Boot device.
4. Proceed with the [install as normal](#chapter-2-installing-omarchy).

The installer detects Mac hardware and applies the needed fixes automatically:

- Broadcom Wi-Fi drivers and firmware.
- The FaceTime HD camera driver on machines with a Broadcom 1570. Its firmware is downloaded from Apple once the Mac is online, since the installer works offline.
- The SPI keyboard driver on the MacBook models that need it, and an NVMe suspend fix for those same models.

### Which Intel Macs work, and how well

What works depends mostly on which Apple security chip the Mac has.

| Mac | Model | Chip | What to expect |
| --- | --- | --- | --- |
| MacBook Pro 13-inch (2011) | A1278 (MacBookPro8,1) | None | Set up automatically |
| MacBook Pro 13-inch (2016, two Thunderbolt 3 ports) | A1706 | T1 | Touch Bar and sound don't work |
| MacBook Pro 13-inch (2016, four Thunderbolt 3 ports) | A1708 | T1 | Touch Bar and sound don't work |
| MacBook Pro 15-inch (2016) | A1707 | T1 | Touch Bar and sound don't work |
| iMac (Retina 5K, 27-inch, 2017) | A1419 | None | See [below](#imac-retina-5k-2017) |
| iMac Pro (2017) | A1862 | T2 | Set up automatically |
| MacBook Pro 13-inch (2018, four Thunderbolt 3 ports) | A1989 | T2 | Set up automatically |
| MacBook Pro 15-inch (2018) | A1990 | T2 | Set up automatically |
| MacBook Air (Retina, 13-inch, 2018) | A1932 | T2 | Set up automatically |
| Mac mini (2018) | A1998 | T2 | Set up automatically |
| MacBook Pro 13-inch (2019, two Thunderbolt 3 ports) | A2159 | T2 | Set up automatically |
| MacBook Pro 13-inch (2019, four Thunderbolt 3 ports) | A2178 | T2 | Set up automatically |
| MacBook Pro 15-inch (2019) | A1990 | T2 | Set up automatically |
| iMac (Retina 5K, 27-inch, 2020) | A2115 (iMac20,1 and iMac20,2) | T2 | Set up automatically |
| MacBook Pro 13-inch (2020, two Thunderbolt 3 ports) | A2265 | T2 | Set up automatically |
| MacBook Pro 15-inch (2020) | A1990 | T2 | Set up automatically |

The T1 chip was used only in the first-generation MacBook Pro models with Touch Bar, from late 2016. The T2 chip followed in 2017 and lasted until the move to Apple Silicon in 2020.

On T2 models, the installer automatically sets up the patched `linux-t2` kernel, the T2 audio configuration, Apple's Broadcom Wi-Fi/Bluetooth firmware, and fan control via `t2fanrd`. The Touch Bar runs on the kernel's built-in Boot Camp-style support.

The community is constantly working on the remaining gaps, so if one is a problem for you, join #omarchy-on-other in the [Discord](https://discord.gg/tXFUdasqhY) and see if there's an up-to-date fix.

#### iMac Retina 5K (2017)

The 2017 27-inch iMac has no T2 chip, so the installer sets it up like the other Intel Macs. It has these known issues:

- The display doesn't run at its native 5120×2880: the panel is two tiles, and the stock driver lights only one.
- Sound doesn't work.
- The brightness control has no effect.
- Sleep hangs the machine, and only a power cycle recovers it.

A community patcher for this model fixes the display, sound and brightness: [omarchy-imac18-3](https://github.com/ahmadtv/omarchy-imac18-3).

### The FaceTime HD camera

Two things to know about the built-in camera on Intel Macs:

**It only works once the Mac has been online.** The camera's firmware is downloaded from Apple. The download starts at boot and is retried every 15 minutes while the network is the problem; if Apple's file has changed, it stops and waits for an Omarchy update. If the camera doesn't appear:

| Command | What it does |
| --- | --- |
| `journalctl -u facetimehd-firmware-fetcher` | Says why the download failed |
| `sudo systemctl restart facetimehd-firmware-fetcher` | Tries the download again |

If the download finished but the camera still isn't there, reboot to load the driver.

**Close camera apps before you hibernate.** The camera driver hangs the machine if it's loaded when the Mac hibernates, so Omarchy unloads it first, and it can't be unloaded while an app has the camera open. In that case hibernation is cancelled with a notification naming the app: close it and hibernate again. That includes hibernating automatically on a critical battery, and suspend-then-hibernate, which is refused before it suspends. Ordinary suspend is refused by the driver itself while the camera is open, without a notification.

## Coming from Omarchy Mac

Omarchy Mac, the earlier Omarchy for Apple Silicon Macs, is now part of Omarchy for Apple Silicon, and every Mac that ran it is supported. Your current install keeps running, and its system packages still update, but it gets no more Omarchy updates.

There's no deadline and no in-place upgrade: you back up, remove the old install, install fresh, and restore. Steps 2 to 5 happen in macOS, so open this page on your phone before you restart.

1. **Back up from Omarchy, off the Mac.** Removing the old install erases it, and macOS can't read the Omarchy disk. Copy your home folder to an external drive or another computer, including SSH and GPG keys, browser profiles and unpushed work. Save your package list with `pacman -Qqe > ~/packages.txt`. Back up macOS too, since removing and installing both resize its disk.
2. **Start your Mac in macOS.** Shut down, hold the power button until the startup options appear, and choose macOS.
3. **Install the Omarchy Installer** as shown in [Installing](#installing).
4. **Remove the old install.** Open the Omarchy Installer and choose _Installation > Remove Omarchy_. It shows what it will delete and returns the space to macOS. If it doesn't recognize your install, it stops without changing the disk. Ask for help in [Discord](https://discord.gg/tXFUdasqhY) rather than deleting partitions by hand, which can erase macOS.
5. **Install Omarchy for Apple Silicon** with the installer.
6. **Restore your files.** Bring your settings back a piece at a time rather than copying all of `~/.config` over the new defaults, since old settings can override them.

# Chapter 6: Unattended Installs

This chapter is for people who install Omarchy on many machines or virtual machines (VMs) and don't want to answer the installer's questions each time. If you're installing your own computer, you can skip it.

The Omarchy ISO can install itself with nobody at the keyboard. You give it its answers as a few files on a small second drive. If the installer finds a second drive labeled `cidata` carrying those files, it copies them off, skips the setup wizard entirely, and reboots into the finished system on its own. There's no special ISO build and no extra boot menu entry: with no such drive attached, nothing changes and you get the normal wizard.

This makes Omarchy great as a base image for disposable dev environments: create a VM in Proxmox or with Packer, boot it, type the disk password once it restarts, SSH in. The `cidata` label isn't Omarchy's invention. It's the one cloud-init, the standard tool for configuring cloud machines, uses for its `NoCloud` drives, so all the common virtualization tooling already knows how to attach such a drive.

## The configuration files

The files are exactly what the installer's own wizard writes, so the easiest way to get a starting set is to run one interactive install (in a VM, say) and copy what it wrote into `/root`:

| File | Required | Purpose |
|------|----------|---------|
| `user_configuration.json` | Yes | Disk, hostname, timezone, keyboard |
| `user_credentials.json` | Yes | Username and password hash, and the disk encryption password |
| `authorized_keys` | No | SSH public keys, one per line |
| `tailscale_authkey` | No | Tailscale auth key for joining your tailnet (your private Tailscale network) on first boot |

A few details on filling them in:

- Generate the password hash for `user_credentials.json` with `openssl passwd -6 "yourpassword"`.
- The disk encryption password goes at the top level of `user_credentials.json` as `encryption_password`. That's where the installer reads it, not from the `disk_encryption` block in `user_configuration.json`. Without it, unless provisioning is deferred, the install stops before it touches a disk.
- The name and email for git commits aren't part of the install. Set them once the machine is up, over SSH for example, with `omarchy setup git --name "Jane Doe" --email jane@example.com`.

Because it holds the disk password, treat the cidata drive as the secret it is.

### Installing with no owner yet

You can also drop in an empty file named `defer-provisioning` in place of `user_credentials.json`. That runs the same [prepare-for-another-owner install](#chapter-2-installing-omarchy) you can trigger interactively: the machine installs with no personal details, and whoever boots it first picks their keyboard and creates their user. That's the mode for imaging rigs, where the drive shouldn't carry anyone's credentials at all.

## SSH access

When `authorized_keys` is present, the install sets the keys up as the user's `~/.ssh/authorized_keys`, enables `sshd` (the service that accepts SSH logins), and opens the firewall for it. A stock Omarchy install ships with that service disabled and the port closed, so an unattended machine would otherwise be unreachable. The install only adds your keys. It doesn't loosen any of the SSH daemon's other authentication settings.

When `tailscale_authkey` is present, the machine joins your tailnet on first boot instead: Tailscale is installed from the ISO's bundled packages, the firewall allows the tailnet interface, and a background job runs the join as soon as the machine actually has network, retrying until it succeeds. Use a reusable, pre-authorized key so one drive image can serve many machines.

## Building the cidata drive

Any filesystem with the right label works. A tiny ISO is the easy way:

```bash
mkdir cidata
cp user_configuration.json user_credentials.json authorized_keys cidata/
genisoimage -output cidata.iso -volid cidata -joliet -rock cidata/
```

Then attach it to the VM alongside the Omarchy ISO. Here's a full Proxmox example:

```bash
qm create 101 --name my-omarchy \
  --bios ovmf --machine q35 --cpu host --cores 4 --memory 8192 \
  --ostype l26 --scsihw virtio-scsi-single \
  --efidisk0 local-lvm:0,efitype=4m,pre-enrolled-keys=0 \
  --scsi0 local-lvm:40,discard=on,iothread=1 \
  --net0 virtio,bridge=vmbr0 --vga virtio --serial0 socket \
  --ide2 local:iso/omarchy.iso,media=cdrom \
  --ide3 local:iso/cidata.iso,media=cdrom \
  --boot order='scsi0;ide2'

qm start 101
```

The boot order lists the disk first on purpose: the empty disk falls through to the ISO on the first boot, and the installed system boots from disk ever after.

## The disk password at boot

Every install is encrypted, so unattended installs aren't fully unattended: someone still has to type the disk password at every boot.

- A machine that must boot with nobody there can turn on [Passwordless login](#passwordless-login) after its first boot.
- With `defer-provisioning`, the first boot unlocks itself for setup, and the password chosen there unlocks the drive from then on.

# Chapter 7: Coming From Mac or Windows

If you've spent years on macOS or Windows, your fingers know a hundred things your brain has forgotten it ever learned. This chapter is the translation layer: where those instincts go in Omarchy. The features themselves are covered in depth elsewhere. This is just the map.

### Super is the center of everything

All the muscle memory you've built around Cmd or the Windows key transfers to one key: Super. That's the Windows key on a PC keyboard, and it's the anchor for nearly every hotkey in Omarchy.

Your Spotlight or Raycast or Start-menu reflex becomes `Super + Space`. That opens the Omarchy menu, which launches apps, changes settings, installs software, captures the screen, and just about everything else. Start typing to filter. `Super + Alt + Space` shows every app on one grid, the way Launchpad does. See [windows & workspaces](#chapter-8-windows--workspaces).

### No desktop icons, and the dock stays out of the way

There are no icons to arrange on the desktop. There is a dock, but it hides once a workspace has a window, until you push the pointer to its edge of the screen (the bottom one unless you move it). See [the dock](#the-dock).

Apps start from a hotkey or from the menu: `Super + Return` for the terminal, `Super + Shift + Return` for the browser, and `Super + K` for a list of everything that's mapped.

The one persistent piece of UI is [the top bar](#chapter-9-the-top-bar), which covers what the menu bar, system tray, and Notification Center did for you before. Nearly every widget on it does something on left, right, and middle click.

### Windows place themselves

The biggest mindset shift: you don't drag windows around or snap them to screen halves. Open a window and it takes the whole screen. Open a second and they split it. You never fish a window out from under another one, because windows don't overlap.

When you genuinely need a floating window, `Super + T` toggles the active one out of the tiling (and back). But give the tiling a real chance first. It's the heart of the whole thing. [Windows & workspaces](#chapter-8-windows--workspaces) walks you through it.

Workspaces will feel familiar: they're macOS Spaces or Windows virtual desktops, except you'll actually use them, because `Super + 1/2/3/4` jumps straight to one and `Super + Shift + 1/2/3/4` sends the active window there. No animation delay, just instant jumps. This means that you might not even need multiple monitors, if you were used to that before.

### Copy and paste just work

On the Mac you had Cmd + C everywhere. On Windows you had Ctrl + C everywhere, except the terminal, where it kills your program. Omarchy gives you `Super + C`, `Super + X`, and `Super + V`, and they work everywhere, including the terminal. No separate reflex to learn for the shell.

Windows folks: your Win + V clipboard history lives on `Super + Ctrl + V`, and it holds images as well as text. See [clipboard](#chapter-11-clipboard).

### The translation table

| You reach for | In Omarchy |
| ------------- | ---------- |
| Spotlight / Raycast / Start menu | `Super + Space`, the Omarchy menu |
| AirDrop | LocalSend, via `Super + Ctrl + S`. See [desktop apps](#localsend) |
| Cmd + Shift + 4 / Win + Shift + S | `Super + Ctrl + Alt + C` or `Print Screen`. See [screenshots & recording](#chapter-14-screenshots--recording) |
| Share screen in a call | Start it from the call, then pick a screen, window, or region. See [screen sharing](#sharing-your-screen-in-a-call) |
| Printers & Scanners | _Print Settings_ in the apps grid (`Super + Alt + Space`). See [how do I add a printer?](#how-do-i-add-a-printer) |
| Notification Center | Notification history on `Super + Shift + Alt + ,` |
| Time Machine (for the system) | Automatic [system snapshots](#chapter-48-system-snapshots) on every update |
| App Store / downloading an installer | _Install_ in the menu, or `omarchy pkg add`. See [other packages](#chapter-17-installing-and-removing-software) |
| System Settings / Control Panel | _Setup_ in the menu, which edits plain config files. See [dotfiles](#chapter-44-configuration-files-dotfiles) |
| Finder / File Explorer | Files, on `Super + Shift + F`. See [desktop apps](#files) |
| Safari / Edge | Google Chrome on `Super + Shift + Return`; pick another under _Setup > Defaults > Browser_. See [browsers](#chapter-18-browsers) |
| Preview / Photos | Omaview for pictures, video and music, Document Viewer for PDFs. See [desktop apps](#omaview) |
| TextEdit / Notepad | Plain, on `Super + Shift + N`; pick another under _Setup > Defaults > Editor_ |

### Some things really are different

A lot of settings live in text files you edit, not panels you click through. That sounds primitive until you realize it means every tweak can be seen, copied to your next machine, and put in version control. The _Setup_ menu drops you straight into the right file and restarts whatever needs restarting when you're done.

Updates come through one command, _Update > Omarchy_, that updates Omarchy itself and every package on the system, taking a snapshot first. No per-app updaters nagging you at random. See [updates](#chapter-47-updates).

Software comes from a package manager, not from downloaded installers. See [other packages](#chapter-17-installing-and-removing-software).

And when you close a window, the app actually quits. There's no macOS limbo where the program keeps running with no windows. `Super + W` (or `Super + Q`, if that's the finger memory you arrived with) means gone.

### On Mac hardware

Omarchy runs well on Intel Macs, and on M1, M2 and M3 Macs with Omarchy for Apple Silicon. See [Mac support](#chapter-5-mac-support). And the keyboard is kind to you: Omarchy doesn't remap anything, and Linux treats the Command key as Super, so Super sits right where Cmd always was. Your thumb won't notice the move.

### Give it two weeks

The instincts transfer faster than you'd think. Skim the [hotkeys](#chapter-10-hotkeys) chapter once, and whenever you blank on a binding, hit `Super + K`. It shows you all of them. That's the only hotkey you actually have to memorize.

# Chapter 8: Windows & Workspaces

Omarchy is a tiling desktop: windows arrange themselves to fill the screen instead of overlapping, and you move between them, and between workspaces (virtual desktops), from the keyboard. Everything in Omarchy happens via the keyboard. _EVERYTHING!_

The quickest way to learn it is to let Omi show you: pick _Learn > Tour with Omi_ in the Omarchy menu, or click the notification you get on a new install. She opens a few apps, moves them around, and then has you try the hotkeys yourself. It takes a couple of minutes, turns your sound on if it's muted, and stops with `Super + D`.

When the system first starts, you get an empty workspace with the top bar and the dock, and you can click an app in the dock or the Omarchy logo in the top bar. But the fast way is to hit `Super + Space` to reveal the Omarchy menu, and from here you can do just about everything.



But the Omarchy menu is not even intended to be the main way to operate the system most of the time. You can get faster than that! All the most important apps are bound directly to individual hotkeys. You start the terminal with `Super + Return` and a browser with `Super + Shift + Return`. Try doing one after the other, and you'll see the magic of Hyprland's tiling in action:



You can then hit `Super + J` to stack them on top of each other instead of side by side:



Hit `Super + J` again to return them to their side-by-side positions. Then try `Super + Shift + Arrow Right` while in the browser to swap the windows.

Now try `Super + Shift + T` to start the Activity Monitor. That will appear as a floating window, with a titlebar to drag it by and buttons to minimize, maximize, tile, and close it. Every floating window gets one, wherever it is. You can tile it using its tile button or `Super + T` (and hit that again to make it floating again, since a tiled window has no titlebar). Now press `Super + Shift + F` to open the file manager. You'll have a neat four-way setup:



### Moving around

These are the hotkeys you'll use all day. The full list is in [hotkeys](#chapter-10-hotkeys), and `Super + K` shows it on screen.

| Hotkey | Function |
| --- | --- |
| `Super + Arrow` | Move focus to the window in that direction. The cursor moves to the center of it, and at the edge of a screen, focus carries on to the monitor on that side |
| `Super + Shift + Arrow` | Swap the window with the one in that direction |
| `Super + 2` | Go to the second workspace |
| `Super + Shift + 2` | Move the focused window to the second workspace (`Super + Shift + 1` moves it back) |
| `Super + Shift + Alt + 2` | Move the focused window to the second workspace without switching to it |
| `Super + W` or `Super + Q` | Close the window |
| `Ctrl + Alt + Delete` | Close all windows |
| `Super + F` | Full screen |
| `Super + Alt + F` | Full width, keeping the top bar |
| `Super + Ctrl + F` | Full screen within the window (good for YouTube!) |

If you hold down `Super` and use the mouse to click on a window, you'll be able to rearrange where it sits. If you hold `Super` and use the right button on the mouse, you can freely resize the window.

### More than one monitor

With more than one monitor, every monitor has workspaces 1 through 10 of its own, and each monitor's top bar shows its own workspaces and the one it's showing.

- `Super + 2` goes to the second workspace of the monitor you're on.
- `Super + Tab` cycles through the workspaces on the monitor you're on.
- `Super + Shift + Ctrl + Arrows` moves the window you're on to the monitor in that direction, onto the workspace it's showing.
- `Super + Shift + Alt + Arrows` moves the workspace you're on over to the monitor in that direction, where it takes the same number if it's free.

A monitor keeps its workspaces when you unplug it: they join another screen's, numbered after the ones it already has, and go back under their old numbers when the monitor returns.

### Dwindle vs scrolling layout

Omarchy's default layout is called dwindle. It keeps all the windows you open on a single workspace visible at all times, even if it has to shrink them down.



But you can also choose to turn a workspace into the scrolling layout where windows are lined up side-by-side, beyond the visible edge of the display. Or you can make it floating, where windows overlap freely and you place them yourself.



Pressing `Super + L` turns a single workspace floating, pressing it again turns it scrolling, and a third press returns it to dwindle. `Super + Alt + L` goes through them the other way.

The top bar marks the workspace you're on with its layout: a square for dwindle, a triangle for floating, and a circle for scrolling. Clicking that mark cycles the layout too, and so does the display key on laptops that have one.

The choice is per workspace, and it sticks. So you can keep workspace 1 on dwindle for browsing and workspace 2 on scrolling for code, and they'll come back that way after a restart.

A window that floats anyway (one you popped out with `Super + T`, or an app that always opens floating) keeps floating when the workspace goes back to tiling.

### The default layout

New workspaces, and any you haven't given a layout of their own with `Super + L`, use the default layout. Pick it under _Appearance > Workspace Layout_: Tiling, Floating, or Scrolling. `omarchy hyprland workspace layout default scrolling` sets it from a terminal.

Changing the default resets every workspace without windows to it, while one with windows on it keeps the layout it has. A window minimized to the dock still counts as a window on the workspace it left.

### Floating workspaces

A floating workspace works like a traditional desktop: windows overlap, and you move and size them yourself. Each window gets a titlebar in your theme's colors, with buttons to minimize, maximize, tile, and close.



- Click a window to bring it forward.
- Resize it from any edge or corner.
- Double-click a titlebar to maximize the window while keeping the top bar in view, and again to get its old size back.
- `Super + M` minimizes the focused window too. A minimized window waits in the dock; click its app to bring it back.

Chrome and other Chromium-based browsers get the same titlebar, because Omarchy sets them to use the system title bar. A browser you've switched back to its own frame skips the titlebar and uses its own header instead; `Super + Alt + F` maximizes it, and `Super + M` minimizes it.

### The dock

Every workspace has a dock, with your pinned apps, everything that's running, and an apps button that opens a grid of every app. `Super + Alt + Space` and _Apps_ in the Omarchy menu open that grid too. The dock stays out while a workspace is empty, and once the workspace has a window it hides until the pointer reaches its edge. A fullscreen window hides it altogether.





| Do this | To |
| --- | --- |
| Click an app | Open it, or bring its window forward. Click again to cycle through its windows |
| Middle-click an app | Open a new window |
| Right-click an app | Keep it in the dock, take it out, or quit it |
| Drag an icon along the dock | Move it. Dragging a running app in among the others keeps it there |
| Drag the apps button toward another edge of the screen | Move the dock there |
| Right-click the apps button | Set _Position_, _Layout_, _Visibility_, and _Background_ |
| Right-click an app on the grid, or press `Delete` | Uninstall it |

A few apps answer a click differently. Files only brings back a window from the workspace you're on and otherwise opens a new one. Terminal and Agent always start another window, though a minimized window comes back first. Apps you keep in the dock are faded while they aren't running.

The apps button's menu, _Appearance_ in the Omarchy menu, and commands in a terminal all change the same settings:

| Setting | What it does | In the Omarchy menu | From a terminal |
| --- | --- | --- | --- |
| _Position_ | Picks the edge of the screen the dock sits on | _Appearance > Dock > Position_ | `omarchy dock position left` |
| _Layout_ | Sets [the default layout](#the-default-layout) | _Appearance > Workspace Layout_ | `omarchy hyprland workspace layout default scrolling` |
| _Visibility_ | Keeps the dock always on, has the first app hide it, or keeps it always hidden | _Appearance > Dock > Visibility_ | `omarchy dock visibility always` |
| _Background_ | Keeps the icons _Glassy_ or _Clear_ always | _Appearance > Dock > Background_ | `omarchy dock background glassy` |

Unless you set a background, the icons stand bare on an empty workspace, and on a glassy shelf that blurs whatever is behind them once the workspace has a window.

To turn the dock off, use _Appearance > Dock > Visibility > Disable_ or `omarchy dock visibility off`. It then only comes out while a window is minimized, so you can get that window back, unless the bar has a [window list or menu bar](#a-taskbar-or-a-menu-bar).

### Desktop icons

The desktop is bare as it comes. _Appearance > Desktop Icons_ puts icons down the left or right side of it, for your computer, home folder, documents, disk, network, browser, terminal, settings and trash. Double-click one to open it.

To have only some of them, name the ones you want, in order:

```bash
omarchy desktop icons left home documents trash
omarchy desktop icons off
```

### Grouping windows

A group is several windows sharing one tile, like tabs. You group windows using `Super + G`. Once you're in a group, every window you start while that's active will belong to the group. You can move between these grouped windows using `Super + Ctrl + Arrow Left/Right` or `Super + Alt + 1/2/3/4` to go directly to grouped windows in order.

You can move a window out of the grouping with `Super + Alt + G` or disassemble the entire group by hitting `Super + G` again. Finally, you can move windows outside the group into it with `Super + Alt + Arrows`.

### Popping windows

You can pop a window out of its workspace allocation with `Super + O`. That'll pin it as a floating window that follows you on whatever workspace you go to. Great for video players and the like.



### Scratchpad workspace

There's a special full-size scratchpad workspace that overlays whatever workspace you're currently on. You access what's on it using `Super + S`, and you place windows there using `Super + Alt + S`.

It works well for controls or a terminal you want to interact with quickly without leaving the current workspace.

### Quake console

Finally, there's a half-height Quake console that drops down over whatever workspace you're currently on. Toggle it with `Super + the key above Tab` (grave on US layouts), and place a window there using `Super + Shift + the key above Tab`.

The first time it opens, it starts a terminal. If you'd rather have your default [agent](#chapter-32-ai-agents) there, pick it under _Setup > Keyboard > Qconsole_. Machines installed before this setting existed stay on the agent until you change it.

While the console holds a single window, it drops down as a centered panel rather than spanning the screen. Put a second app on it and it goes back to the full width, so the two have room to sit side by side.

To move a window off either the scratchpad or the console, send it directly to another workspace with something like `Super + Shift + 1`.

### It takes some getting used to!

It takes a little while to get used to navigating your desktop like this, but once you do, it'll be hard to go back to a traditional mouse-driven desktop experience!

# Chapter 9: The Top Bar

The strip along the top of your screen is the top bar. It shows your workspaces, the clock, and the state of sound, network, battery and the rest, and every icon on it opens a panel where you change those things. It's the one piece of the desktop that's always on screen, so it's worth knowing what all those little glyphs do.

The top bar is part of the Omarchy shell, the single program that also draws the menu, the notifications, the volume and brightness popups, and the lock screen. That's why it themes perfectly with everything else and why a panel opens instantly instead of starting a new app.

## What's on it by default

The top bar has three sections:

- **Left:** the Omarchy logo (which opens the Omarchy menu) and the workspace indicators.
- **Center:** the status [indicators](#indicators), the clock, Elsewhen (a world clock), the weather, and an Omarchy update badge.
- **Right:** the system tray (icons from running apps), the keyboard layout, agents, bluetooth, audio, network, display, and power. When several people [share the computer](#sharing-a-computer), there is an icon for switching between them at the end.






A few of those only show up when they have something to say:

- The keyboard layout appears only if you've configured more than one layout or input method.
- The update badge appears only when there's an Omarchy update waiting.
- A camera widget appears on the right while your webcam is in use, with gamma, contrast, and saturation for its picture.
- A Shure MV7+ widget appears on the right while that microphone is plugged in.

## Clicking around

Nearly every widget does something on left, right, and middle click, and several respond to scrolling. This is the part people miss: the right and middle buttons are where a lot of the good stuff hides.

| Widget | Left | Right | Middle / scroll |
| --- | --- | --- | --- |
| Menu | Omarchy menu | New terminal | — |
| Workspaces | Focus that workspace on this monitor | — | Scroll: next/previous workspace |
| Clock | Calendar popup | Cycle the label format | Middle: timezone picker |
| World clock | World clock panel | Refresh | Middle: refresh |
| Weather | Forecast popup | Full weather as a notification | Middle: refresh |
| Audio | Audio panel | Mute | Middle: panel · scroll: volume |
| Microphone | Mute the mic | — | Middle: audio panel · scroll: input volume |
| Network | Network panel | — | — |
| Bluetooth | Bluetooth panel | Toggle the radio | — |
| Display | Display panel | — | Scroll: brightness |
| Power | Power panel | Toggle the battery percentage | — |
| Media | Play/pause | Cover-art popup | Middle: next · scroll: prev/next |
| Agents | Agents panel | Launch your agent | Middle: refresh usage |
| Tray | Hover to reveal the drawer | Right on the chevron to manage | — |
| Omarchy update | Run the update | — | — |

Not everything in that table is on your top bar out of the box. The media widget (what's playing now, with a scrolling track and artist) and the microphone widget are both built in but off by default. Add them if you want them, as described under [rearranging the bar](#rearranging-the-bar).

## The panels

Clicking an icon on the top bar opens a panel, which is a proper popup with sliders, lists, and keyboard navigation rather than a tooltip. Each one also has a hotkey, so you never have to aim at a 16-pixel glyph:

| Hotkey | Panel |
| --- | --- |
| `Super + Ctrl + A` | Audio |
| `Super + Ctrl + N` | Network |
| `Super + Ctrl + B` | Bluetooth |
| `Super + Ctrl + D` | Display |
| `Super + Ctrl + P` | Power |
| `Super + Ctrl + Alt + D` | Calendar |
| `Super + Ctrl + Alt + E` | World clock |
| `Super + Ctrl + X` | Agents |
| `Super + Ctrl + 1-9` | Toggle the nth panel in the right section |

Bluetooth, Audio, Display, and Power are also in the Omarchy menu under _Setup > Hardware_, and Wi-Fi under _Setup > Network_, each for as long as its icon is on the bar.

The panels aren't read-outs. They're where you actually do the thing:

- **Audio** has a master volume slider, an output-device picker, and a per-app mixer, so you can turn down that one browser tab without touching everything else.
- **Network** scans for Wi-Fi, shows signal strength, connects, and lets you pick a DNS provider.
- **Bluetooth** lists your devices with connect/disconnect and battery levels. Pairing a new one is covered under [sound and Bluetooth](#sound-and-bluetooth).
- **Power** shows your battery's charge, size, and health, and how much battery the last sleep used. It charts the last 24 hours of battery level and time on power (hover an hour to see what it used) alongside your screen-on time. It also limits charging to spare the battery (with a one-time top-up to 100% for when you travel), and switches power profiles (it remembers a separate choice for battery and AC).
- **Display** shows one display at a time, with its brightness, text size, scale, resolution, and refresh rate. With more than one screen, a map below shows them all at their relative sizes: drag one next to another to arrange them, right-click one to rotate it, or switch the whole setup between Extend and Mirror. See [monitors](#chapter-34-monitors) for more.
- **Clock** opens a month grid with ISO week numbers and month stepping.
- **World clock** keeps a row per city, with its weather and how its day is going. Search finds towns as well as time zones, so Fort Lauderdale is Fort Lauderdale and not New York. If the line at the top names the wrong city, click it and say where you are. Pick somewhere on another time zone and the system clock moves there too, which is handy when you travel. Hover a city and click the person button to say who lives there: plain names, or `@` GitHub handles to bring their faces along.

Every panel takes the keyboard as well as the mouse: the arrows move, `Return` activates, `Tab` steps to the neighbouring panel, and `Esc` closes.

`Super + Ctrl + 1-9` counts panels left to right in the right section, skipping the tray since it has no panel of its own. So the number matches the icon you'd point at.

### Tailscale and Dropbox

Two more widgets appear on the top bar only once you install the matching service from _Install > Service_, and both do more than report status. See [commercial apps & services](#chapter-22-commercial-apps--services) for the services themselves.

The **Tailscale** panel connects and disconnects your tailnet (the private network Tailscale makes of your machines), switches between accounts, and picks an exit node, a machine your internet traffic leaves through (your own machines and Mullvad regions both show up in that list).

It also browses your machines. With one selected, `s` sends files to it over Taildrop, Tailscale's file transfer, which is the fastest way to move a file to your phone or another laptop. `c` copies the machine's IP, `n` its name, and `d` its full DNS name. There's a send button on each machine row too, if you'd rather click. The same thing from the terminal is `omarchy tailscale send <machine> [file...]`. See [networking](#chapter-36-networking) for more.

The **Dropbox** panel handles login, shows how much storage you've used, and lists recently synced files.

Removing either service takes its widget back off the top bar.

## Sound and Bluetooth

Two panels cover everything about what you hear and what hears you: Audio on `Super + Ctrl + A` and Bluetooth on `Super + Ctrl + B`. Both also open from their icons in the top bar.

### Connecting Bluetooth headphones, speakers, mice, and keyboards

1. Put the device in pairing mode. That's usually a long press on its power or Bluetooth button until a light blinks.
2. Open the Bluetooth panel with `Super + Ctrl + B`. It scans as soon as it opens. If Bluetooth is off, turn it on in the panel first.
3. Find the device under _AVAILABLE_ and hit _Pair_.

That's it. The device moves up to _CONNECTED_, and from then on it reconnects by itself when it's switched on nearby. It stays in the panel under _PAIRED_ while it's away, where you can _Connect_ it by hand, _Disconnect_ it, or _Forget_ it to start over.

If sound keeps coming out of the laptop after headphones connect, pick them as the output in the Audio panel.

### Picking where sound comes out and goes in

The Audio panel has three parts:

- _OUTPUT_ has the volume, and every place sound can go: laptop speakers, headphones, a monitor over HDMI, a Bluetooth speaker. Click one to send everything there, including what's already playing. AirPods with noise cancelling also show their battery and three listening modes here: _Noiseless_ blocks out the world, _Adaptive_ adjusts to it, and _Transparent_ lets it in.
- _INPUT_ does the same for microphones.
- _SOURCES_ lists each app that's making sound right now with a volume of its own, so you can turn down one browser tab or a game without touching the rest. It only shows up while something is playing.

On the keyboard, the volume and mute keys do what you'd expect, and `Alt` with volume up or down moves in finer steps. `Shift + Mute` jumps to the next output, which is the quick way to flip between speakers and headphones. The microphone mute key mutes the mic.

### From the terminal

| Command | What it does |
| --- | --- |
| `omarchy bluetooth status` | Whether Bluetooth is on, and what's connected |
| `omarchy bluetooth on`, `off`, `toggle` | The Bluetooth radio, remembered across reboots |
| `omarchy bluetooth scan` | Look for nearby devices |
| `omarchy bluetooth pair "AirPods Pro"` | Pair, trust, and connect a device, by name or address |
| `omarchy bluetooth connect`, `disconnect`, `forget` | The same as the panel's buttons |
| `omarchy audio output switch` | Jump to the next output |
| `omarchy audio output volume raise`, `lower`, `mute-toggle` | Volume, or `+1` and `-1` for fine steps |
| `omarchy audio input mute` | Mute or unmute the microphone |

If sound or Bluetooth stops working altogether, see [troubleshooting](#chapter-50-troubleshooting).

## Indicators

The little cluster in the center is the indicators widget. These are status glyphs for modes you've turned on: do not disturb, night light, a queued [reminder](#chapter-13-reminders), an active screen recording, and stay awake, plus warnings, red in most themes, while passwordless sudo or [passwordless login](#passwordless-login) is on. They light up when the mode is active and otherwise stay out of the way. Hover just beside them, where the inactive ones would sit, and those fade in dimmed, so you can click one to turn it on without knowing its hotkey. Clicking an active one turns it back off. One more is status only: a remote session lights up red while someone is connected to this machine through gliff. The modes themselves are covered in [toggles](#chapter-16-toggles-idle--the-screensaver).

While [Omarchy Dictation](#chapter-15-text-extraction--dictation) is listening, a microphone appears in the bar. Click it to stop recording and paste the text.

If you'd rather they were always visible, set `alwaysShow` to `true` on the `omarchy.indicators` entry in [the config file](#the-config-file). And if you only care about some of them, list the ones you want in `items`: `["Dnd", "Reminder", "NightLight"]`. You can have more than one indicators widget, so different sections can show different subsets.

## Rearranging the bar

You don't have to open a config file to move things. You do it with the mouse:

- **Move the bar.** Grab an empty patch of the bar around the center and drag it toward another screen edge, and the bar moves there. Left, right, top, or bottom all work, and every widget adapts (vertical bars fall back to compact icon-only forms). A click-and-hold starts the same drag.
- **Change its background.** Double-left-click that same empty space to cycle the bar background from clear to glassy to opaque.
- **Move a widget.** Drag any widget to reorder it or throw it into another section. The other widgets slide apart to make room where it will land.

The middle of the bar is a box: whatever is in it stays centered as one group, and the widgets either side of it hang off its edges. While you drag a widget the box shows as an outline, or a line across the bar when it's empty, and you can drop into it or beside it. When a drop would land in the box, the box grows to take the widget in.

A widget you want around but not always in view can go in the tray's drawer: drag it onto the tray, and the drawer opens to take it. It sits there after the app icons, shows up whenever the drawer does, and keeps its drawer open while its panel is up. Drag it back out onto the bar to put it back.

If you'd rather pick from a menu, _Appearance > Menu Bar_ has the position, and _Background_ picks how the bar is drawn: _Opaque_, _Glassy_ (see-through, with what's behind it blurred), or _Clear_.

The same things have commands, which is what you want for a [dotfiles](#chapter-44-configuration-files-dotfiles) setup:

```bash
omarchy bar position bottom
omarchy bar background glassy  # opaque, glassy, none, or cycle
omarchy bar move omarchy.weather --section centerBegin --index 0
omarchy bar move omarchy.bluetooth --section tray  # into the tray's drawer
omarchy bar set omarchy.clock format "HH:mm"
omarchy bar defaults          # back to the shipped layout
```

To add or remove a widget entirely, use the plugin commands. `omarchy plugin list` prints every widget the shell knows about with its id, and then:

```bash
omarchy plugin enable omarchy.media --section centerEnd
omarchy plugin disable omarchy.weather
```

### A taskbar or a menu bar

Three more widgets are built in and off by default, for a bar that works like the one on the computer you came from. They show on a bar along the top or bottom.

| Widget | What it is | Turn it on |
| --- | --- | --- |
| Window list | The workspace's windows by icon and title. Click one to focus it, or to minimize the one you're in; middle-click closes it | `omarchy plugin enable omarchy.window-list` |
| Menu bar | Menus for the app you're in and its windows, and one for the system when the Omarchy menu isn't on the bar | `omarchy plugin enable omarchy.menu-bar` |
| Screen title | The Omarchy version and the memory that's free | `omarchy plugin enable omarchy.screen-title` |

The window list and the menu bar also bring minimized windows back. Without either, a dock that's off comes out while a window is minimized.

The Omarchy menu can carry a word beside its logo, such as Start:

```bash
omarchy bar set omarchy.menu label Start
```

The menu opens in the middle of the screen. To have it open against its button instead, as a start menu does:

```bash
omarchy bar set omarchy.menu attached true --json
```

## Hiding the bar

`Super + Shift + Space` toggles the bar off and back on. Panels and hotkeys keep working, you just get the pixels back. It's also in the menu under _Appearance > Menu Bar > Hide_.

## The config file

All of it is stored in `~/.config/omarchy/shell.json`, under the `bar` key. Here's a trimmed version:

```json
{
  "version": 1,
  "bar": {
    "position": "top",
    "background": "none",
    "layout": {
      "left": [{ "id": "omarchy.menu" }, { "id": "omarchy.workspaces" }],
      "centerBegin": [{ "id": "omarchy.indicators" }],
      "center": [{ "id": "omarchy.clock", "format": "HH:mm" }],
      "centerEnd": [{ "id": "omarchy.weather" }],
      "right": [{ "id": "omarchy.audio" }, { "id": "omarchy.power" }]
    }
  }
}
```

Every widget is one entry in one of the five layout arrays, and its settings sit inline on that entry. There's no separate settings file and no `config` sub-object. The clock's `format`, `formatAlt` (what right-click cycles to), and `verticalFormat` all live right there on `{ "id": "omarchy.clock" }`.

`center` is the box in the middle of the bar: everything in it is centered on the screen as one group. `centerBegin` and `centerEnd` hang off either side of the box, which is how the clock stays dead center even as the weather and update badge come and go. Put more than one widget in `center` and they're centered together; leave it empty and `centerBegin` and `centerEnd` meet in the middle of the bar.

One rule worth internalizing: **once you have your own `shell.json`, it's the one that counts**. Until you customize anything, the shell reads Omarchy's default file. The moment you drag a widget, run `omarchy bar`, or edit the file yourself, you own it. Omarchy doesn't merge its defaults into your file, so new default widgets in future Omarchy releases won't appear on your bar automatically. `omarchy bar defaults` puts the shipped layout back whenever you want a clean slate.

The same file also holds your idle timings at the top level, outside the `bar` key. See [idle](#idle).

# Chapter 10: Hotkeys

This is the reference for every hotkey Omarchy sets up. You don't need to learn it by heart: `Super + K` shows all the main hotkeys on screen (`Super + Alt + K` for the Tmux ones and `Super + Ctrl + K` for the Herdr ones). If you're just starting out, read [windows & workspaces](#chapter-8-windows--workspaces) first.

Super is the Windows key on a PC keyboard and Command on a Mac one.

## How hotkeys are laid out

Every hotkey sits on a plane, set by its modifiers, and each plane has one job. That's what keeps the hotkeys from blurring together, and it means you can usually guess where something lives.

| Plane | What lives there | Examples |
| --- | --- | --- |
| `Super + key` | The system: windows, workspaces, layouts, and core menus | `Super + Space` Omarchy menu, `Super + W` close window, `Super + F` full screen |
| `Super + Shift + key` | Apps | `Super + Shift + B` browser, `Super + Shift + E` email, `Super + Shift + N` editor |
| `Super + Ctrl + key` | Panels and system menus | `Super + Ctrl + A` audio, `Super + Ctrl + N` network, `Super + Ctrl + C` capture menu |
| `Super + Ctrl + Alt + key` | Quick actions and notices | `Super + Ctrl + Alt + T` show time, `Super + Ctrl + Alt + B` battery, `Super + Ctrl + Alt + C` screenshot |

Adding `Alt` to a hotkey gives you a variant of the same thing, never something unrelated:

- `Super + Shift + B` opens the browser; `Super + Shift + Alt + B` opens a private window
- `Super + Shift + E` opens email; `Super + Shift + Alt + E` starts a new one
- `Super + F` goes full screen; `Super + Alt + F` goes full width
- `Super + Ctrl + C` opens the capture menu; `Super + Ctrl + Alt + C` skips the menu and takes a screenshot

When adding a hotkey:

1. Pick the plane from what it does, then pick the key.
2. Don't move an existing hotkey to make room. Find a free key on the right plane.
3. Only use `Alt` for a variant of the hotkey without it.

A few hotkeys break these rules because they're convenient. `Shift` with an arrow or `Tab` moves or reverses instead of opening an app, and `Print`, the media keys, `Alt + Tab`, and `Ctrl + Alt + Del` work the way they do everywhere else. They're exceptions, not patterns to copy.

If a default doesn't suit you (say you want `Super + Shift + S` for screenshots like on Windows), rebind it under _Setup > Keyboard > Keybindings_ in the Omarchy menu.

## Navigating

See [windows & workspaces](#chapter-8-windows--workspaces) for a walk through these.

### Menus and help

| Hotkey | Function |
| --- | --- |
| `Super + Space` | Omarchy menu (apps and everything else) |
| `Super + Alt + Space` | Apps grid |
| `Super + D` | Start or stop talking with Omi (say "stop" to end) |
| `Super + Escape` | System menu (suspend, restart, etc) |
| `Super + Ctrl + L` | Lock computer |
| `Super + K` | Show all hotkeys |
| `Super + Alt + K` | Show tmux hotkeys |
| `Super + Ctrl + K` | Show herdr hotkeys |
| `Super + I` | Switch input language (with more than one layout or input method) |
| `Super + Shift + I` | Switch input language back |

### Windows and focus

| Hotkey | Function |
| --- | --- |
| `Super + W` or `Super + Q` | Close window |
| `Ctrl + Alt + Del` | Close all windows |
| `Super + M` | Minimize window to the dock |
| `Super + T` | Toggle window between tiling/floating |
| `Super + J` | Toggle window position (horizontal/vertical) |
| `Super + O` | Toggle popping window into sticky'n'floating |
| `Super + F` | Go full screen |
| `Super + Alt + F` | Go full width |
| `Super + Ctrl + F` | Go full screen inside window |
| `Super + Arrow` | Move focus to window in direction of arrow, crossing to the monitor on that side at the screen's edge |
| `Super + Shift + Arrow` | Swap window with another in direction of arrow, including one on the monitor on that side |
| `Super + Left Mouse` | Drag window around |
| `Super + Right Mouse` | Resize window |
| `Alt + Tab` | Cycle forward through windows on the active workspace |
| `Alt + Shift + Tab` | Cycle backward through windows on the active workspace |

### Layouts

| Hotkey | Function |
| --- | --- |
| `Super + L` | Cycle through the dwindle, floating, and scrolling layouts |
| `Super + Alt + L` | Cycle through the layouts in reverse |

### Workspaces

| Hotkey | Function |
| --- | --- |
| `Super + 1…9/0` | Jump to specific workspace (0 is 10) on the focused monitor |
| `Super + Tab` | Jump to next workspace on the focused monitor |
| `Super + Shift + Tab` | Jump to previous workspace on the focused monitor |
| `Super + Ctrl + Tab` | Jump to former workspace on the focused monitor |
| `Super + Shift + 1…9/0` | Move window to workspace on the focused monitor |
| `Super + Shift + Alt + 1…9/0` | Move window to workspace on the focused monitor without following |
| `Super + Scroll Wheel` | Scroll through workspaces on the focused monitor |
| `Super + S` | Toggle full scratchpad |
| `Super + Alt + S` | Move window to full scratchpad |
| `Super + U` | Show or hide the agent workspace, where agents work out of your way |
| `Super + the key above Tab` (grave on US layouts) | Toggle Quake console |
| `Super + Shift + the key above Tab` (grave on US layouts) | Move window to Quake console |

On a touchpad, three- and four-finger swipes switch workspaces, move windows, and open the menu and the Quake console; see [keyboard, mouse, and trackpad](#chapter-35-keyboard-mouse-trackpad) for the gestures.

### Monitors and zoom

| Hotkey | Function |
| --- | --- |
| `Super + Shift + Ctrl + Arrows` | Move window to the monitor in that direction |
| `Super + Shift + Alt + Arrows` | Move workspace to the monitor in that direction |
| `Ctrl + Alt + Tab`| Cycle focus forward through monitors |
| `Ctrl + Alt + Shift + Tab`| Cycle focus backwards through monitors |
| `Super + /` | Step forward through monitor scaling options |
| `Super + Alt + /` | Step backward through monitor scaling options |
| `Super + Ctrl + Z` | Zoom in on screen (repeat for more zoom) |
| `Super + Ctrl + Alt + Z` | Zoom fully out from screen |

### Resizing windows

| Hotkey | Function |
| --- | --- |
| `Super + Minus` | Expand window left |
| `Super + Equal` | Shrink window left |
| `Super + Shift + Minus` | Shrink window up |
| `Super + Shift + Equal` | Expand window down |
| `Super + Alt + Minus/Equal` | Same resizing in smaller steps |
| `Super + Ctrl + Minus/Equal` | Same resizing in bigger steps |
| `Super + Alt + Home` | Save window width |
| `Super + Home` | Restore saved window width |

Resizing uses the two keys right of 0, whatever your keyboard prints on them: `-` and `=` on US keyboards, `+` and `´` on Danish and Swedish, `+` and `\` on Norwegian, `ß` and `´` on German, `'` and `¡` on Spanish, and `-` and `^` on Japanese (JIS). `Super + K` lists them as your keyboard prints them. On JIS, `Super + ^` is `Super + Equal`, while `Super + Shift + -` (which types `=`) is `Super + Shift + Minus`. Monitor scaling and the password manager use `/`; on layouts that type `/` only with Shift, as most European ones do, they use the key left of right Shift instead (`-` on Danish and German).

### Window groups

| Hotkey | Function |
| --- | --- |
| `Super + G` | Toggle window grouping |
| `Super + Alt + G` | Move window out of grouping |
| `Super + Alt + Tab` | Cycle between windows in grouping |
| `Super + Alt + Shift + Tab` | Cycle backward between windows in grouping |
| `Super + Alt + Scroll Wheel` | Cycle between windows in grouping |
| `Super + Alt + 1/2/3/4/5` | Jump to specific window in grouping |
| `Super + Alt + Arrow` | Move window into grouping in direction of arrow, including one on the monitor on that side |
| `Super + Ctrl + Left/Right` | Move between windows inside a tiling group |

## System controls

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + A`           | Audio panel    |
| `Super + Ctrl + B`           | Bluetooth panel    |
| `Super + Ctrl + N`           | Wifi/network panel    |
| `Super + Ctrl + D`           | Display panel    |
| `Super + Ctrl + P`           | Power panel    |
| `Super + Ctrl + X`           | Agents panel    |
| `Super + Ctrl + Alt + D`           | Calendar panel    |
| `Super + Ctrl + Alt + E`           | World clock panel    |
| `Super + Ctrl + 1-9`           | Toggle bar panel by position    |
| `Super + Ctrl + S` | Share menu (via LocalSend) |
| `Super + Ctrl + C` | Capture menu (screenshot, recording, color picker) |
| `Super + Ctrl + O` | Toggle menu |
| `Super + Ctrl + H` | Hardware menu |
| `Super + Ctrl + E` | Emoji picker |
| `Super + Ctrl + .` | Transcode media |
| `Super + Shift + Ctrl + A` | Start your default agent |
| `Power` key | System menu |
| `Copilot` key | Start or stop talking with Omi |

## Adjustments

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Shift + Brightness Up` | Maximum screen brightness |
| `Shift + Brightness Down` | Minimum screen brightness |
| `Alt + Brightness Up/Down` | Precise 1% brightness changes |
| `Alt + Volume Up/Down` | Precise 1% volume changes |
| `Keyboard Brightness Up/Down` | Keyboard backlight brighter/dimmer |
| `Keyboard Backlight` | Cycle the keyboard backlight levels |
| `Ctrl + Brightness Up/Down` | Keyboard backlight brighter/dimmer, on keyboards without their own keys |
| `Mic Mute` | Mute the microphone |
| `Shift + Mute` | Switch audio output |
| `Touchpad Toggle` | Turn the touchpad on or off |
| `Display` key | Cycle the workspace layout |
| `Alt + Play` | Next track |
| `Alt + Shift + Play` | Previous track |

## Launching apps

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Return`           | Terminal    |
| `Super + Alt + Return` | Tmux terminal |
| `Super + Ctrl + Return` | Herdr (agent manager) |
| `Super + Shift + Return` or `Super + Shift + B`  | Browser    |
| `Super + Shift + Alt + B`           | Browser (private/incognito)    |
| `Super + Shift + F`           | File manager    |
| `Super + Shift + Alt + F`           | File manager in cwd of terminal    |
| `Super + Shift + M`           | Music (Spotify)    |
| `Super + Shift + Alt + M`           | Music (cliamp)    |
| `Super + Shift + /`           | Password manager (1password)    |
| `Super + Shift + Q` or `Calculator` key  | Calculator (Omacalc)    |
| `Super + Shift + D`           | Docker (lazydocker, once installed)    |
| `Super + Shift + T`           | Activity (btop)    |
| `Super + Shift + N`           | Editor (Plain, or your chosen default)  |
| `Super + Shift + C`           | Calendar ([HEY](https://hey.com/))  |
| `Super + Shift + E`           | Email ([HEY](https://hey.com/))  |
| `Super + Shift + Alt + E`           | New email ([HEY](https://hey.com/))  |
| `Super + Shift + A`           | AI (ChatGPT)  |
| `Super + Shift + Alt + A`           | AI (Grok)  |
| `Super + Shift + G`           | Messenger (Signal)  |
| `Super + Shift + P`           | Google Photos  |
| `Super + Shift + S`           | Google Maps  |
| `Super + Shift + Alt + G`           | Messenger (WhatsApp)  |
| `Super + Shift + Ctrl + G`           | Messenger (Google)  |
| `Super + Shift + O`           | Obsidian  |
| `Super + Shift + W`           | Writing (Omawrite)  |
| `Super + Shift + X`           | X |
| `Super + Shift + Alt + X`           | X (new post) |
| `Super + Shift + Y`           | YouTube |

Change or add hotkeys under _Setup > Keyboard > Keybindings_.

On the China edition, the hotkeys for services that don't work in mainland China go to their local stand-ins: `Super + Shift + A` opens DeepSeek, `Super + Shift + Alt + A` Qwen, `Super + Shift + Y` Bilibili, `Super + Shift + S` Amap, and `Super + Shift + X` Weibo. The Spotify, Signal, HEY, WhatsApp, Google Messages, and Google Photos hotkeys are left unbound there.

## Universal clipboard

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + A`           | Select all in apps that support `Ctrl + A`    |
| `Super + C`           | Copy    |
| `Super + X`           | Cut (not in terminal)    |
| `Super + V`           | Paste    |
| `Super + Ctrl + V`           | Clipboard manager    |

These work everywhere, including the terminal. See [clipboard](#chapter-11-clipboard).

## Capture

| Hotkey              | Function                       |
| ------------------- | ------------------------------ |
| `Print Screen`            | Screenshot                      |
| `Super + Ctrl + Alt + C`            | Screenshot (the same shot, for keyboards with no Print Screen key) |
| `Super + Ctrl + C` | Capture menu |
| `Alt + Print Screen`            | Screenrecord                     |
| `Super + Shift + Ctrl + Alt + C` | Screenrecord with no audio, skipping the menu (hit again to stop) |
| `Super + Print Screen` | Color picker |
| `Super + Ctrl + Print Screen` | Text extraction to clipboard |
| `Super + Alt + [` | Make webcam overlay smaller while recording |
| `Super + Alt + ]` | Make webcam overlay larger while recording |
| `Alt + Shift + L` | Copy current URL from webapp or browser |
| `Alt + Shift + D` | Download the video on the current page to `~/Videos` |
| `Alt + Space` | Start/stop dictation (requires _Setup > Dictation > Engine_) |
| `Right Alt` | Hold to dictate (requires _Setup > Dictation > Engine_) |

With screenrecordings, the hotkey first asks which audio you want, then starts recording. Hit it again to stop. See [screenshots and recording](#chapter-14-screenshots--recording) for the details.

All capture options are also accessible under _Trigger > Capture_ in the Omarchy menu (`Super + Space`).

## Notifications

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + ,` | Act on latest notification: open it or press its only button, pick from its choices, or dismiss it when it has none  |
| `Super + Shift + ,` | Dismiss all notifications |
| `Super + Ctrl + ,` | Control notifications with the keyboard  |
| `Super + Alt + ,` | Dismiss latest notification  |
| `Super + Shift + Alt + ,` | Open notification history  |
| `Super + Ctrl + Alt + ,` | Toggle silencing notifications  |

## Style

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + T` | Pick a new theme (also `Super + Ctrl + Shift + Space`) |
| `Super + Ctrl + W` | Pick theme background (also `Super + Ctrl + Space`) |
| `Super + Backspace` | Toggle transparency on a window |
| `Super + Ctrl + Backspace` | Toggle single-window square aspect |

Add your own background images with _Appearance > Background > Install_ in the Omarchy menu.

All style options are also accessible under _Appearance_ in the Omarchy menu (`Super + Space`).

## Toggles

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + I` | Toggle locking on idle |
| `Super + Ctrl + Delete` | Toggle laptop display on/off |
| `Super + Ctrl + Alt + Delete` | Toggle laptop display mirroring |
| `Super + Shift + Space` | Toggle the top bar  |
| `Shift + Play` | Switch to next media source |
| `Super + Shift + Backspace` | Toggle window gaps |
| `Super + Ctrl + Alt + F` | Toggle full screen desktop (top bar + window gaps) |

## Reminders

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + R` | Set a reminder  |
| `Super + Ctrl + Alt + R` | See all reminders  |
| `Super + Ctrl + Shift + R` | Clear all reminders  |

## Notices

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Super + Ctrl + Alt + T` | Show time as notification  |
| `Super + Ctrl + Alt + B` | Show battery as notification  |
| `Super + Ctrl + Alt + W` | Toggle weather as notification  |

## Tmux

Most Tmux hotkeys start with the prefix key: press it, let go, then press the next key. The prefix is `Ctrl + Space` (`Ctrl + B` also works). You can change these hotkeys in `~/.config/tmux/tmux.conf`. See [terminal](#tmux-1) for what Tmux is.

### Panes

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + v` | Split pane beside (vertical) |
| `Prefix + h` | Split pane below (horizontal) |
| `Prefix + x` | Kill pane |
| `Prefix + z` | Toggle pane zoom (fullscreen) |
| `Alt + Return` | Split pane below (no prefix) |
| `Alt + Shift + Return` | Split pane beside (no prefix) |
| `Alt + Escape` | Kill pane (no prefix) |
| `Ctrl + Alt + Arrows` | Move between panes |
| `Ctrl + Alt + Shift + Arrows` | Resize panes |

### Windows

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + c` | New window |
| `Prefix + k` | Kill window |
| `Prefix + r` | Rename window |
| `Alt + 1-9` | Go to specific window |
| `Alt + Arrow Left/Right` | Move between windows |
| `Alt + Shift + Arrow Left/Right` | Move window left/right |

### Sessions

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + C` | New session |
| `Prefix + K` | Kill session |
| `Prefix + R` | Rename session |
| `Prefix + N` | Next session |
| `Prefix + P` | Previous session |
| `Alt + Arrow Up/Down` | Move between sessions |
| `Prefix + s` | List sessions |
| `Prefix + d` | Detach from session |

### Copy mode (vi-style)

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + [` | Enter copy mode |
| `v` | Begin selection (in copy mode) |
| `y` | Copy selection (in copy mode) |

### General

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Prefix + q` | Reload config |
| `Prefix + ?` | Show Tmux hotkeys |
| `Prefix + :` | Command prompt |

### Tmux layout functions

These functions must be run inside a Tmux session. See [Tmux layout functions](#tmux-layout-functions-1) for what each one looks like.

| Command | Function |
| ------- | -------- |
| `tdl <ai> [<second_ai>]` | Create dev layout with editor, AI, and terminal |
| `tdlm <ai> [<second_ai>]` | Create dev layout per subdirectory |
| `tds` | Create dev square with editor, diff watcher, terminal, and opencode |
| `tsl <count> <command>` | Create multi-pane swarm layout |

## Ghostty Terminal

Ghostty is one of the [terminals](#chapter-25-terminal) you can install using _Install > Terminal_ in the Omarchy menu.

| Hotkey                  | Function              |
| ----------------------- | --------------------- |
| `Ctrl + Shift + E` | New split below |
| `Ctrl + Shift + O` | New split beside |
| `Ctrl + Alt + Arrows` | Move between splits |
| `Super + Ctrl + Shift + Arrows` | Resize split by 10 lines |
| `Super + Ctrl + Shift + Alt + Arrows` | Resize split by 100 lines |
| `Ctrl + Shift + T` | New tab  |
| `Ctrl + Shift + Arrows` | Move between tabs |
| `Alt + Numbers` | Go to specific tab |
| `Shift + Pg Up/Down` | Scroll the history |
| `Ctrl + Left mouse` | Open link in browser |

## File Manager

| Hotkey              | Function                       |
| ------------------- | ------------------------------ |
| `Ctrl + L`            | Go to path                     |
| `Space`               | Preview file (arrows navigate) |
| `Alt + Up`       | Go up to parent folder        |

## Neovim (w/ lazyvim)

### Navigation

| Hotkey                   | Function                        |
| ------------------------ | ------------------------------- |
| `Space`                    | Show command options            |
| `Space Space`              | Open file via fuzzy search      |
| `Space E`                  | Toggle sidebar                  |
| `Space G G`                | Show git controls               |
| `Space S G`                | Search file content             |
| `Ctrl + W W`               | Jump between sidebar and editor |
| `Ctrl + Left/right arrow`  | Change size of sidebar          |
| `Shift + H`                      | Go to left file tab             |
| `Shift + L`                      | Go to right file tab            |
| `Space B D`                | Close file tab                  |

### While in sidebar

| Hotkey                   | Function                        |
| ------------------------ | ------------------------------- |
| `A`                        | Add new file in parent dir      |
| `Shift + A`                | Add new subdir in parent dir    |
| `D`                        | Delete highlighted file/dir     |
| `M`                        | Move highlighted file/dir       |
| `R`                        | Rename highlighted file/dir     |
| `?`                        | Show help for all commands      |

[See all the Neovim hotkeys configured by LazyVim](https://www.lazyvim.org/keymaps).

## Quick Emojis

You can use `Super + Ctrl + E` to show a complete emoji picker that types your pick straight into the app you're in, or you can use these quick access options. Press `Shift + CapsLock`, let go, then type the two keys that follow.

| Hotkey       | EM | Clue       |
| ------------ | -- | ---------- |
| `Shift + CapsLock M S` | 😄 | smile      |
| `Shift + CapsLock M C` | 😂 | cry        |
| `Shift + CapsLock M L` | 😍 | love       |
| `Shift + CapsLock M V` | ✌️ | victory    |
| `Shift + CapsLock M H` | ❤️ | heart      |
| `Shift + CapsLock M Y` | 👍 | yes        |
| `Shift + CapsLock M N` | 👎 | no         |
| `Shift + CapsLock M F` | 🖕 | fuck       |
| `Shift + CapsLock M W` | 🤞 | wish       |
| `Shift + CapsLock M R` | 🤘 | rock       |
| `Shift + CapsLock M K` | 😘 | kiss       |
| `Shift + CapsLock M E` | 🙄 | eyeroll    |
| `Shift + CapsLock M I` | 😉 | wink       |
| `Shift + CapsLock M P` | 🙏 | pray |
| `Shift + CapsLock M D` | 🤤 | drool      |
| `Shift + CapsLock M M` | 💰 | money      |
| `Shift + CapsLock M X` | 🎉 | xellebrate |
| `Shift + CapsLock M 1` | 💯 | 100%       |
| `Shift + CapsLock M T` | 🥂 | toast      |
| `Shift + CapsLock M O` |👌 | ok |
| `Shift + CapsLock M G` |👋 | greeting |
| `Shift + CapsLock M A` |💪 | arm |
| `Shift + CapsLock M B` |🤯 | blowing |

## Quick Completions

| Hotkey       | Completion       |
| ------------ |  ---------- |
| `Shift + CapsLock Space Space` | — (mdash)   |
| `Shift + CapsLock Space N` | Your name (as entered on setup)  |
| `Shift + CapsLock Space E` | Your email (as entered on setup)  |

You can add more of your own by editing `~/.XCompose`, then running `omarchy restart xcompose` in the terminal to get the changes picked up.

# Chapter 11: Clipboard

Omarchy gives you one set of clipboard hotkeys that work (almost) everywhere, including the terminal, plus a clipboard history that holds both text and images.

| Hotkey | Function |
| ------- | ----------- |
| `Super + A` | Select all |
| `Super + C` | Copy |
| `Super + X` | Cut |
| `Super + V` | Paste |
| `Super + Ctrl + V` | Clipboard history |

Usually on Linux, you need `Ctrl + Shift + C/V` to copy'n'paste in the terminal and `Ctrl + C/V` to do it everywhere else. That's hard to get used to for anyone who hasn't been born and bred on Linux! So too is the switch from Super to Ctrl, if you're coming from the Mac. The unified hotkeys tackle both problems.

Use `Super + A`, then `Super + C` to copy everything in a focused text field or other app that supports `Ctrl + A`. In a terminal, `Ctrl + A` moves to the start of the command line instead of selecting its text.

_Note that most [coding agents](#chapter-32-ai-agents) will use `Ctrl + V` for pasting images, but `Super + V` for pasting text._

### Clipboard history

`Super + Ctrl + V` opens the clipboard history, which is provided by the Omarchy shell and works for both text and images.

| Key | Function |
| --- | --- |
| `Return` | Paste the entry straight into the app you were in |
| `Shift + Return` | Only copy it to the clipboard |
| `Alt + Return` | Open it |
| `Delete` | Remove it from the history |
| `Shift + Delete` | Clear the whole history |



You can also search the history just by starting to type:

# Chapter 12: Notifications & Notices

Notifications from apps and from Omarchy itself land in the top-right corner of the focused display, unless your theme puts them in another. Notices are notifications you ask for with a hotkey: the date and time, battery status, and current weather.

## Notifications

Notifications from the same app or site stack into a deck, so a chatty Slack channel doesn't push your build failure off the screen. Hover a deck to fan it out; nothing new slides in under your pointer while you're reading. Click a card to jump to where it came from. Right-click, middle-click, or hit the ✕ to dismiss it.

Cards offer what they carry: _Copy code_ for verification codes (kept out of [clipboard history](#chapter-11-clipboard) and cleared after a minute), plus any buttons the app provides. Links in a notification's text open when clicked.

### Notification hotkeys

| Hotkey | Function |
| --- | --- |
| `Super + ,` | Dismiss the newest notification, or open what it points to when it offers that |
| `Super + Alt + ,` | Dismiss only the last one |
| `Super + Shift + ,` | Dismiss them all |
| `Super + Shift + Alt + ,` | Open the history |
| `Super + Ctrl + ,` | Control notifications with the keyboard |
| `Super + Ctrl + Alt + ,` | Silence notifications, or stop silencing them |

`Super + Ctrl + ,` lets you use notifications without the mouse. The newest notification is selected and its buttons numbered: press a number to use one, `Return` to click the notification, `↑` and `↓` to move between notifications, `Delete` to dismiss one, and `Esc` to give the keyboard back. It also lets go on its own after a few idle seconds.

### Silencing notifications

`Super + Ctrl + Alt + ,` silences notifications (do not disturb). Nothing pops up while it's on, and the crossed-out bell indicator sits in the top bar to remind you why the desktop has gone quiet. It's also under _Trigger > Toggle_ in the Omarchy menu, with the other [toggles](#chapter-16-toggles-idle--the-screensaver).

Three kinds of message still get through: Omarchy's own confirmations for something you just did ("Theme changed", "Screenshot saved"), critical alerts sent from the command line, and verification codes. Chat apps that mark everything critical to force their way in front of you don't qualify.

Notifications are held back the same way while a window is fullscreen on that display, so a game or a video isn't interrupted.

Nothing is lost, though. Put the last few back on screen, held back or not, with `Super + Shift + Alt + ,`. History is kept for a day.

## Hotkey notices

### Date & Time

`Super + Ctrl + Alt + T`



### Weather

`Super + Ctrl + Alt + W`



The location is detected from your IP address, which is usually close enough, but not always. You can pin it down with `omarchy weather location --set Malibu`, or be exact about it by adding coordinates: `omarchy weather location --set Malibu 34.0259,-118.7798`. Run `omarchy weather location` on its own to see where it thinks you are, and `--clear` to go back to auto-detection.

Units (°C or °F) follow the pinned place's country when one is saved, and picking a search suggestion saves its country for you. From the terminal, pass a two-letter country code: `omarchy weather location --set Melbourne -37.8136,144.9631 --country AU` keeps Melbourne in °C even when your system language is US English. Without a saved country, units follow the country the weather service reports, then your system's language and formats.

### Battery

`Super + Ctrl + Alt + B`

# Chapter 13: Reminders

A reminder is a countdown timer with a message: set one for a number of minutes, and you get a notification when the time is up.

| Hotkey | Function |
| --- | --- |
| `Super + Ctrl + R` | Set a reminder |
| `Super + Ctrl + Alt + R` | See all reminders |
| `Super + Ctrl + Shift + R` | Clear all reminders |

Everything is also accessible via _Trigger > Reminder_ in the Omarchy menu. From the terminal, `omarchy reminder 7 'Tea ready'` sets one for seven minutes.

A queued reminder shows as an indicator in [the top bar](#indicators).

# Chapter 14: Screenshots & Recording

Everything you can grab off the screen hangs off the `Print Screen` key. One key on its own takes a picture, and the modifiers take a recording, a color, or the text inside a region. If your keyboard doesn't have a `Print Screen` key at all, `Super + Ctrl + Alt + C` takes the same screenshot, and `Super + Ctrl + C` opens the whole set as a menu.

| Hotkey | Function |
| ------ | -------- |
| `Print Screen` | Screenshot |
| `Super + Ctrl + Alt + C` | Screenshot |
| `Alt + Print Screen` | Screenrecord (or stop the one that's running) |
| `Super + Shift + Ctrl + Alt + C` | Screenrecord with no audio, skipping the menu (hit again to stop) |
| `Super + Print Screen` | Color picker |
| `Super + Ctrl + Print Screen` | Extract text from a region |
| `Super + Ctrl + C` | Capture menu |
| `Super + Ctrl + .` | Transcode a picture or video |

## Screenshots

Hit `Print Screen` (or `Super + Ctrl + Alt + C`) and Omasnap, Omarchy's screenshot tool, captures the focused monitor before its overlay appears, so nothing shifts under you while you aim. Drag a freeform region, click a window to capture it, or click open space to capture the whole monitor. Press `S` before drawing to capture a scrolling region. Changed your mind? Hit the same key again to dismiss Omasnap.

After you select an area, Omasnap saves the capture, copies it to the clipboard, and shows a notification with its thumbnail, like a saved screen recording does. Choose Open to view the saved shot in your image viewer, or Edit to annotate it.

The annotation editor can draw arrows, lines, shapes, highlights, numbered markers, text, and secure redactions. It can also crop or cut out part of the image, extract its text, and add a backdrop. In the editor, press `Return` to copy and save the finished PNG, `Ctrl + C` to copy it without saving, or `Ctrl + S` to save it without copying.

Saved screenshots land in `~/Pictures/Screenshots` by default, with a name such as `screenshot-2026-08-13_14-22-05-firefox.png`. Set the `OMASNAP_SCREENSHOT_DIR` environment variable to use another directory. See [the FAQ](#chapter-51-faq) for where to put environment variables. Omasnap creates the directory when it saves the first shot. Set `[output] autosave = false` in `~/.config/omasnap/omasnap.conf` to disable automatic saving; captures are then only copied, and shown in a preview for 7 seconds that you can keep on screen with its pin button or `Ctrl + P`.

From the terminal, `omarchy screenshot` opens the same overlay, and you can choose its starting mode: `omarchy capture screenshot region`, `windows`, `fullscreen`, or `scroll`. A second argument of `copy` or `save` sends the shot straight to that destination. To edit before output, use `omarchy screenshot --editor=overlay` for a fullscreen editor or `omarchy screenshot --editor=window` for a separate window.

### Driving the picker from the keyboard

While the selection is up, you don't have to use the mouse at all:

| Key | Function |
| --- | -------- |
| `S` | Toggle scrolling-region mode |
| `Super + Arrow keys` | Move among windows in Window mode |
| `Return` | Capture the highlighted window |
| `Ctrl + A` | Capture the full focused monitor |
| `R` | Restore the last region drawn in this session |
| `Esc` | Dismiss Omasnap |

These bindings only exist while Omasnap is open, so they can't collide with anything in your own config.

## Screen recording

`Alt + Print Screen` opens _Trigger > Capture > Screenrecord_, which asks what you want on the soundtrack: no audio, desktop audio, desktop plus microphone, or desktop plus microphone plus webcam. That last one only shows up if you actually have a camera plugged in. Pick one and Omarchy's recording picker lets you drag a region or click a window or monitor. To skip the menu and record with no audio right away, hit `Super + Shift + Ctrl + Alt + C`.

The result is an MP4 in `~/Videos`, named `screenrecording-2026-08-13_14-22-05.mp4`. Set `OMARCHY_SCREENRECORD_DIR` to change that, but note that unlike the screenshot directory, this one has to exist already, or the recording refuses to start.

Recording runs on gpu-screen-recorder, which encodes on the GPU at 60fps and falls back to the CPU if it has to. Anything larger than 4K is recorded at 4K, so the file plays everywhere. On GPUs it doesn't support, such as Apple Silicon's, Omarchy records with wf-recorder instead.

While you're recording, a little indicator shows up in the top bar. Click it to stop. You can also stop with `Alt + Print Screen` again, or with the _Stop Screenrecording_ entry under _Trigger > Capture > Screenrecord_, which only appears while something is actually recording.

Stopping does a bit of tidying before it hands you the file: the first frame gets trimmed, and if there's audio, its loudness is evened out (to -14 LUFS) and the pop at the very start is muted out. Then a notification appears with a thumbnail from the recording. Choose _Open_ to play the file in Omaview, or _Cut_ to trim it in Omacut.

### Visible hotkeys

Making a screencast? Turn on _Trigger > Toggle > Visible Hotkeys On_ (or run `omarchy toggle visible-hotkeys`), and every hotkey you press shows up on screen as a row of keys. Only combinations with `Super`, `Ctrl` or `Alt` are shown, never what you type, so a password won't end up in the recording. _Visible Hotkeys Off_ in the same place turns it off again.

### The webcam overlay

When you record with a webcam, the camera appears as a pinned, cropped portrait window in the bottom-right corner of whatever you're recording. If it's sitting on top of something you need, resize it on the fly:

| Hotkey | Function |
| ------ | -------- |
| `Super + Alt + [` | Make the webcam overlay smaller |
| `Super + Alt + ]` | Make the webcam overlay larger |

There are three sizes (small, medium, and large) and the hotkeys step between them. Medium is the default. They're proportional to the recording, so the camera takes up the same share of the frame whether you're recording a 1080p monitor or a 6K one. And if you recorded a region rather than a whole display, the overlay anchors to that region's corner rather than the monitor's, so it stays inside the shot.

You can also call it directly with `omarchy capture webcam resize small`, or `reset` to go back to medium.

## Sharing your screen in a call

When you hit the share button in a video call, whether that's in Google Meet, Zoom, Teams, or Slack in the browser or as a web app, Omarchy opens its own picker and asks what the other side should see. It follows your theme, and shows a preview of every choice.

1. Start sharing from the call, the same way you would on any other system.
2. Pick what to share: one of your screens (that's the tab the picker opens on), a single window, or a region you drag out.
3. Click the preview. One click is enough.

Stop sharing from the call itself.

The same picker comes up for any other app that asks to capture your screen.

## Text, QR codes, and colors

`Super + Ctrl + Print Screen` selects a region and puts the text in it on the clipboard. That's covered in [text extraction](#text-extraction).

_Trigger > Capture > QR Code_ does the same trick for QR codes. Select the region with the code in it, and the decoded value goes to the clipboard. It only looks for QR codes, not other barcodes.

The decoded value goes to the clipboard and nowhere else. It isn't printed, it isn't in the notification, and it doesn't stick around in [clipboard history](#clipboard-history). QR codes routinely carry secrets, like the setup code for two-factor authentication, and you don't want that in a log. Pasting still works fine.

`Super + Print Screen` (or _Trigger > Capture > Color_) turns the cursor into an eyedropper. Click anything on screen and the color lands on the clipboard. Press the hotkey again to back out without picking.

## Transcoding before you share

A 4K screen recording or a raw HEIC off your phone is often too big to just send. `Super + Ctrl + .` (or _Trigger > Transcode_) fixes that. It offers you a fuzzy file picker over `~/Pictures` and `~/Videos`, then asks for a format and a size.

Pictures go to jpg or png at high, medium, or low, which cap the width at 3160, 2160, and 1080 pixels. Videos go to mp4 or an animated gif at 4k, 1080p, or 720p. The converted file is written next to the original with the resolution in the name (`demo-1080p.mp4`), and the path is copied to the clipboard as a file URI, so you can paste it directly into an app that takes file drops.

It works from the terminal too, if you already know what you want: `omarchy transcode ~/Videos/demo.mov mp4 1080p`. There's also `omarchy transcode ascii`, which turns an image into ASCII art. That one's mostly for [branding](#chapter-42-branding).

### Upscaling and transcribing

Two more commands use [local models](#local-models), so nothing leaves your machine:

- `omarchy media upscale photo.png --5k` makes a picture larger, and saves it next to the original. Set up the model first with `omarchy models use best upscale`.
- `omarchy media transcribe meeting.m4a` prints what's said in a recording or video, and `omarchy media transcribe talk.mp4 -o talk.srt` makes subtitles. Set up the model first with `omarchy models use best voice`.

## Sending it somewhere

Once you've got the file, `Super + Ctrl + S` opens the Share menu and sends it to another device on your network via LocalSend. See [LocalSend](#localsend) for that.

# Chapter 15: Text Extraction & Dictation

Two ways to get text without typing it: pull it out of anything on screen, or speak it.

### Text Extraction

Hit `Super + Ctrl + Print Screen` to select a region on the screen for text extraction. Tesseract, an open source OCR (text recognition) engine, will then quickly convert that selection into text and place it on the clipboard. Then you just hit `Super + V` to paste. It's also under _Trigger > Capture_ in the Omarchy menu, with the rest of the [capture tools](#chapter-14-screenshots--recording).

This is very helpful for grabbing addresses out of image footers or phone numbers embedded in website headlines.



### Dictation

Hold down `Right Alt` and talk, and the dictated text appears in the focused input area. Or press `Alt + Space` to start dictating and again to stop.

Two dictation backends (the programs that do the transcribing) are supported, and the same hotkeys work with both. Choose one through _Setup > Dictation > Engine_ in the Omarchy menu. Selecting a backend installs it if needed and makes it the default for dictation.

| Backend | How it works | Settings |
| --- | --- | --- |
| [Superwhisper](https://superwhisper.com/) | The default on fresh installs in every other language, where pressing `Alt + Space` for the first time installs it (a 65MB download). Uses cloud processing without offline model downloads | Its own settings window, where you choose cloud or local processing. It's kept up to date by `omarchy update` |
| [Omarchy](https://github.com/omacom/omarchy-dictation) | The default on fresh installs in Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish and Vietnamese, and it hears by itself which of them you speak. Runs entirely on your machine, with no account or background service. A 430MB download, plus about 440MB on Intel Panther Lake, where it runs on the NPU. Also takes out "um"s and false starts | Nothing to set up. It types all at once when you stop, or as you speak with _Setup > Dictation > Live_. Names in the window you dictate into come out right, as it reads the window while you talk, without storing or sending anything. List other names and terms it gets wrong under _Setup > Dictation > Words_, one to a line. While it listens, music and videos pause, a microphone icon shows in the top bar and a glow follows your voice along the bottom of the window |

Run `omarchy default dictation` to see which one is selected.

A few things to know about the keys:

- `Right Alt` also starts dictation when used together with another modifier, so use `Left Alt` for hotkeys that need Alt.
- On keyboard layouts where `Right Alt` is AltGr, including when such a layout is one you switch to, hold it on its own for a moment to dictate. AltGr pressed together with another key still types its character.
- Selecting Superwhisper disables its own hold hotkey and sets its own toggle to `Ctrl + Alt + Space`, keeping it separate from Omarchy's recording keys. Superwhisper requires at least one recording hotkey of its own, and its cancellation hotkey stays available. No Superwhisper configuration is needed in `~/.config/hypr/`.
- If you set up dictation before `Alt + Space` became the default, you may still have `F9` for push-to-talk or `Super + Ctrl + X` to toggle dictation. The agents panel also uses `Super + Ctrl + X`. To free those keys for apps and the panel, remove any legacy dictation bindings under _Setup > Keyboard > Keybindings_.

For your own hotkeys and scripts, use `omarchy dictation start`, `omarchy dictation stop`, and `omarchy dictation toggle`. The selected backend handles the recording and transcription.

### Adding another backend

Additional backends can integrate without changing Omarchy:

- Provide an executable named `omarchy-dictation-<backend>` on `PATH` that accepts `start`, `stop`, and `toggle` and returns promptly, with a nonzero status on failure. `stop` must succeed when the provider is idle or unavailable.
- Provide `omarchy-install-dictation-<backend>` for setup; `omarchy default dictation <backend>` launches it. It configures the provider and calls `omarchy-dictation-use <backend>` after successful setup, which stops the previous backend and saves the selection.
- Backend names use lowercase letters, digits, and hyphens.
- Add a menu entry under `setup.dictation.engine` through an Omarchy menu extension to call that selector.
- Optional desktop integration can live in `${XDG_CONFIG_HOME:-$HOME/.config}/<backend>/shortcuts.lua`.

# Chapter 16: Toggles, Idle & the Screensaver

A lot of what you change day to day isn't really a setting. It's a mode you flip on for an hour and off again: night light while you're working late, do not disturb while you're presenting, stay awake while you're watching something. Omarchy calls those toggles, and they all work the same way: a hotkey, a menu entry, and a command, all hitting the same switch.

This chapter also covers what happens when you step away: the screensaver, the idle lock, and the lock screen.

### The toggle menu

`Super + Ctrl + O` opens _Trigger > Toggle_ directly, or you can walk there from the Omarchy menu (`Super + Space`). Switches for how the desktop looks sit next to it, under _Appearance_.

From the terminal, the same switches are `omarchy toggle <thing>`. Run `omarchy toggle` on its own to see the whole group.

| Toggle | Hotkey | Command |
| ------ | ------ | ------- |
| Night light | — | `omarchy toggle nightlight` |
| Silence notifications | `Super + Ctrl + Alt + ,` | `omarchy toggle notification silencing` |
| Stay awake (no idle lock) | `Super + Ctrl + I` | `omarchy toggle idle` |
| Crash capture | — | `omarchy toggle crash-capture` |
| Screensaver | — | `omarchy toggle screensaver` |
| [Herdr](https://herdr.dev) theme sync | — | `omarchy toggle theme sync` |
| Top bar | `Super + Shift + Space` | `omarchy toggle bar` |
| Full screen desktop (no bar, no gaps) | `Super + Ctrl + Alt + F` | `omarchy toggle fullscreen desktop` |
| Animations, blur and shadows | — | `omarchy toggle animations` |
| Touchpad | `Touchpad Toggle` key | `omarchy device touchpad` |
| Touchscreen | — | `omarchy device touchscreen` |
| Suspend | — | `omarchy toggle suspend` |
| Hybrid GPU | — | `omarchy device gpu hybrid` |

The touchpad, touchscreen, and hybrid GPU switches live under _Trigger > Hardware_ (`Super + Ctrl + H`) rather than under Toggle, since they only show up when you actually have that hardware. A touchpad or touchscreen you turn off stays off after a restart.

_Appearance_ holds the top bar (under _Menu Bar_) and animations, plus a few things that aren't `omarchy toggle` commands but behave the same: battery percentage in the top bar, the default workspace layout, and under _Windows_, window gaps (`Super + Shift + Backspace`) and the 1-window square aspect (`Super + Ctrl + Backspace`).

When the desktop has no GPU to draw with and has to draw on the CPU instead, as on Macs whose GPU isn't supported yet, in most virtual machines, or when a graphics driver fails to load, Omarchy turns off animations, blur and shadows for that session and tells you so once with a notification. _Appearance > Animations On_ brings them back, and Omarchy remembers that for later sessions too.

To check a toggle from a script, use `omarchy toggle enabled`, which answers with its exit code:

```bash
omarchy toggle enabled screensaver-off && echo "screensaver is off"
```

Most toggles are a flag file under `~/.local/state/omarchy/toggles/`. The flags are named for the off state (`screensaver-off`, `suspend-off`, `bar-off`), so their presence means the feature is disabled.

### Indicators in the top bar

When a mode is on, you get a small glyph in the middle of the top bar next to the clock. Click it to turn the mode back off. See [indicators](#indicators) for what each one means and how to keep them always visible.

### Night light

Night light warms the screen to 4000K, and toggling it again puts it back to 6500K. Flip it from the toggle menu (`Super + Ctrl + O`) or with `omarchy toggle nightlight`. It's driven by a program called hyprsunset, which the toggle starts for you if it isn't already running.

By default, the screen stays untouched until you ask for warmth. If you'd rather have it switch by the clock, open _Setup > Config > Hyprsunset_ and replace the profile with a time profile:

```
profile {
    time = 20:00
    temperature = 4000
}
```

Then start hyprsunset at login by adding `o.launch_on_start("hyprsunset")` to `~/.config/hypr/autostart.lua`. The 4000K/6500K pair used by the toggle is fixed, so _Setup > Config > Hyprsunset_ is also where you go if you want a different temperature.

### Do not disturb

`Super + Ctrl + Alt + ,` silences notifications, and the crossed-out bell indicator sits in the top bar while it's on. Nothing is lost: silenced notifications are held back, and `Super + Shift + Alt + ,` puts the last few back on screen. See [silencing notifications](#silencing-notifications) for what still gets through.

### Idle

When you stop using the machine, the screensaver starts after two and a half minutes and the screen locks after five. The timings are a top-level `idle` block in `~/.config/omarchy/shell.json`:

```json
{
  "version": 1,
  "idle": {
    "screensaver": 150,
    "lock": 300
  }
}
```

Both numbers are seconds counted from the moment you went idle, not from each other. So with the defaults, the lock screen takes over at five minutes, whether or not the screensaver ran. Save the file and the shell picks up the new timings right away.

If you dismiss the screensaver before the lock deadline, that counts as activity and the pending lock is cancelled. You don't get locked out for glancing at your machine.

To stop locking on idle entirely, `Super + Ctrl + I` (or `omarchy toggle idle`) flips stay awake on, and the coffee cup indicator appears in the top bar. That's the one to hit before a long presentation or a build you want to watch. Hit it again to go back to normal. `omarchy toggle idle status` prints the current state as JSON if you need it from a script.

This is about locking and the screensaver, not power. Suspend and hibernation have their own setup in [system sleep](#chapter-37-power-sleep--hibernation).

### The screensaver

Omarchy's screensaver is ASCII art running through random text effects, one instance per monitor. Any key, click, scroll or mouse movement closes it.

You can start it on demand from _System > Screensaver_ (`Super + Esc` opens the System menu), which forces it up even if you've turned the idle screensaver off. It has no hotkey of its own by default.

`omarchy toggle screensaver` is what turns the idle one off, if you'd rather go straight from working to locked.

The logo it draws is yours to change, under _Appearance > Branding > Screensaver_. Upload a png or svg and Omarchy converts it to ASCII. See [branding](#chapter-42-branding).

That one is called Terminal Effects, and it's the default, but it isn't the only one. Pick _Medusa_ under _Appearance > Screensaver_ for translucent jellyfish swimming toward the light, in your theme's colors. Picking one shows it straight away.

_Install_ below the list adds one from a git repository (`omarchy screensaver install <url>`), and _Update_ and _Remove_ show up once you have some of your own. Or have your agent make one from scratch: ask for flying toasters, a starfield, or whatever you remember fondly, and the omarchy-make-screensaver skill takes it from there. A screensaver someone else made is code running on your machine, like a [plugin](#chapter-46-shell-plugins), so install from people you trust. On a machine with no GPU to draw with, like most virtual machines, Omarchy shows Terminal Effects whatever you picked.

### The lock screen

`Super + Ctrl + L` locks the machine. That runs the lock screen from the Omarchy shell, blanks the display, resets your keyboard layout to the first one so you're not typing your password in the wrong alphabet, and, if you have it running, locks 1Password on the way out.

The lock screen takes a password, and it'll take a fingerprint too once you've set one up. That, and the other ways to authenticate, are covered in [hardware authentication](#chapter-38-hardware-authentication).

`omarchy lock screen layout` picks how it looks: `field` for the password field alone, `clock` for a large clock over it, `corner` for a small clock in the corner, or `splash` for the same screen that unlocks your drive. `omarchy lock screen blur off` leaves the wallpaper sharp, and `omarchy-shell lock preview` shows the result without locking. Some themes bring a lock screen of their own, and yours is back when you switch to the next theme. If you pick another look over it, `omarchy lock screen layout theme` goes back to the theme's.

# Chapter 17: Installing and Removing Software

Omarchy is built on Arch, which has an amazing wealth of software packaged and ready to install. There are two sources: the official Arch repositories, and the Arch User Repository (AUR), where the community packages nearly everything else.

Everything goes through the Omarchy menu (`Super + Space`):

| You want to | Menu | Terminal |
| --- | --- | --- |
| Install an official package | _Install > Package_ | `omarchy pkg add [package]` |
| Install from the AUR | _Install > AUR_ | |
| Remove a package | _Remove > Package_ | `omarchy pkg drop [package]` |

Each menu entry opens a list of packages and fuzzy filters it as you type. To remove an app you can see in the apps grid, there's a quicker way: see [uninstalling an app](#uninstalling-an-app). Removing a package also removes the system-wide config files it installed and any automatically installed dependencies that no other package needs. Your own settings for it, in your home directory, stay.

Just remember that the AUR isn't vetted by the Arch team. It's like RubyGems or npm. Anyone can upload.

The _Install_ menu also has one-click installers for the common picks, set up to fit Omarchy: see [browsers](#chapter-18-browsers), [development tools](#chapter-31-development-tools), [AI](#chapter-32-ai-agents), [commercial apps and services](#chapter-22-commercial-apps--services), [web apps](#chapter-19-web-apps), and [gaming](#chapter-23-gaming). To clear out the software Omarchy came with, see [the FAQ](#how-do-i-get-rid-of-all-the-extra-software).

## Flatpak

Omarchy doesn't set up Flatpak out of the box, because nearly everything is already an Arch or AUR package, and those are kept current by the same update as the rest of the system. But some apps only come as a Flatpak, and adding it takes one command:

```
omarchy install flatpak
```

After that, `flatpak install` works as it does anywhere else, and the apps show up in the Omarchy menu and the apps grid next to everything else. They aren't touched by Omarchy's own updates, so run `flatpak update` yourself now and then. NVIDIA GeForce NOW, under _Install > Gaming_, comes as a Flatpak and sets this up for you.

## AppImages

An AppImage is a single file that is the whole app. There's nothing to install: make it executable and run it.

```
chmod +x ~/Downloads/Something.AppImage
~/Downloads/Something.AppImage
```

If it complains about FUSE, run it with `--appimage-extract-and-run` added, or install the piece it's missing with `omarchy pkg add fuse2`.

It won't be in the Omarchy menu or the apps grid, and it updates itself or not at all. If the same app is in the AUR, that's usually the better route.

## Uninstalling an app

The quickest way to remove an app is from the apps grid (`Super + Alt + Space`): right-click the app, or select it and press `Delete`. That works whether it came from a package, a Flatpak, or is one of your [web apps](#chapter-19-web-apps).

Most of what you install through the _Install_ menu has a matching entry under _Remove_, and _Remove > Package_ handles anything else. Uninstalling an app asks for your password and tells you when it's gone.

# Chapter 18: Browsers

Omarchy ships with [Google Chrome](https://www.google.com/chrome/) as the default browser. `Super + Shift + Return` (or `Super + Shift + B`) opens it, and `Super + Shift + Alt + B` opens a private window. It's themed to match the rest of your system, and it's what every [web app](#chapter-19-web-apps) runs inside.



Chrome opens straight to a browser window: there's no welcome screen or sign-in prompt, usage statistics and crash reports aren't sent to Google, and the ad privacy prompts are switched off. You can still sign in to your Google account from the profile button whenever you want sync.

If Chrome isn't your taste, you're not stuck with it. Under _Install > Browser_ in the Omarchy menu you'll find [Chromium](https://www.chromium.org/) (the plain open-source build Chrome is made from), Edge, Brave, Brave Origin, Firefox, [Zen](https://zen-browser.app/), and [Ladybird](https://ladybird.org/) (Edge on x86 machines only). Pick one and Omarchy installs it, sets it up with sensible defaults, and applies your current theme to it.

## Making one the default

Installing a browser doesn't promote it. To switch, go to _Setup > Defaults > Browser_ and pick one. The current default is marked with a check, and picking a browser you don't have yet installs it first.

From the terminal it's:

```bash
omarchy default browser firefox
```

Run it with no argument and it tells you the current default. This sets the default for the whole system, so it's not just Omarchy's hotkeys that follow along. Anything that opens a link, from a chat app to a terminal command, goes to the browser you picked.

## Copy URL and Download Video

The Chromium-family browsers (Chromium itself, Chrome, Edge, Brave, and Brave Origin) come with three Omarchy extensions: two that reach out of the browser and into the rest of your system, and one that tidies up WhatsApp.

**Copy URL** puts the current tab's address on your clipboard with `Alt + Shift + L`. That's faster than clicking into the address bar and copying, and because it goes through the system clipboard rather than the browser's, you get an Omarchy notification confirming it and the URL is immediately available in [clipboard history](#chapter-11-clipboard) and every other app. There's a toolbar button too, if you prefer clicking.

**Download Video** grabs the video playing on the page you're looking at with `Alt + Shift + D`. It hands the URL to [yt-dlp](https://github.com/yt-dlp/yt-dlp), so it works on far more than YouTube, and the download lands in `~/Videos`. A notification follows the download with its name and size, and plays the video when you click it at the end. If the download fails, it says why and offers to try again. Set `OMARCHY_YTDLP_DIR` if you'd rather the files went somewhere else. See the [FAQ](#chapter-51-faq) for where to put environment variables.

Both extensions talk to Omarchy through a small helper that gets installed for you along with the browser. That's the piece that lets a web page's video end up in your home directory and a URL end up in your clipboard history, which a normal extension can't do on its own.

**WhatsApp Slim** makes WhatsApp Web follow your system theme and collapses its chat list when the window is narrow.

These are Chromium-family only. Firefox and Zen don't get them.

## Firefox and Zen

Firefox and Zen are a different family, so they get different treatment: Omarchy sets them up with sensible defaults and switches them into native Wayland mode (Wayland is the display system Omarchy runs on), which you want for fractional scaling and smooth trackpad scrolling.

They don't get the Chromium extensions above, and they're not themed by Omarchy, so those parts of the experience are yours to set up.

## Ladybird

Ladybird is a browser written from scratch, with its own engine rather than Chromium's or Firefox's. It's still in alpha, so expect sites that don't work yet, and Omarchy installs it as it comes: no extensions, no theme, no policies. It has no private window either, so `Super + Shift + Alt + B` opens it with a temporary profile that's deleted when you close it. [Web apps](#chapter-19-web-apps) keep running in Chrome or Chromium.

## Removing one again

Any of these browsers, Chrome included, can be taken back off under _Remove > Browser_. Links then go to Chrome or Chromium if the other one is still installed.

# Chapter 19: Web Apps

A web app is a website in its own frameless window, with its own entry in the Omarchy menu and apps grid and, if you like, its own hotkey. It feels like an app, but it's your browser underneath. Omarchy ships with a set of them, and you can add any site.

## Adding your own

Add a web app using _Install > Web App_ in the Omarchy menu (`Super + Space`). It'll ask you for the app name, the app URL, and the icon URL, if it can't retrieve the icon from the site itself. You can get great PNG icons for many popular web apps on [Dashboard Icons](https://dashboardicons.com).

It'll then be accessible through the Omarchy menu (`Super + Space`). To give it a hotkey, or change one of the existing ones, go to _Setup > Keyboard > Keybindings_.

If you wish to remove a web app, just go to _Remove > Web App_ in the Omarchy menu.

Two things to know:

- It's best to log into all your accounts using a regular browser before using the web apps. The frameless window doesn't work well with 1Password, so it's easier to be logged in already.
- When you're in a web app, you can copy the current URL to the clipboard using `Alt + Shift + L`.

## The web apps that come installed

| Web app | Hotkey | What it is |
| --- | --- | --- |
| [HEY](https://www.hey.com/) Email | `Super + Shift + E` (`Super + Shift + Alt + E` for a new email) | An email service that's a great alternative for people tired of Gmail, Outlook, or Apple Mail. It's made by [37signals](https://37signals.com/), where Omarchy originated |
| HEY Calendar | `Super + Shift + C` | The calendar that comes with HEY |
| [Basecamp](https://basecamp.com/) | Omarchy menu | A project management service that helps small teams move faster, with everything in one place instead of a mishmash of Trello, Slack, Asana, Notion, or whatever. Also made by 37signals |
| [ChatGPT](https://chatgpt.com) | `Super + Shift + A` | The most popular AI chat bot in the world |
| [Grok](https://grok.com) | `Super + Shift + Alt + A` | xAI's chat bot |
| [WhatsApp](https://www.whatsapp.com/) | `Super + Shift + Alt + G` | One of the most popular messaging services in the world. It opens with Omarchy's WhatsApp Slim extension, which makes it follow your theme and collapses the chat list when the window is narrow |
| Google Maps | `Super + Shift + S` | |
| X | `Super + Shift + X` (`Super + Shift + Alt + X` for a new post) | Where news breaks |
| [YouTube](https://youtube.com/) | `Super + Shift + Y` | The most popular video platform in the world |
| [Netflix](https://www.netflix.com/) | Omarchy menu | Included on new installs |
| [Zoom](https://zoom.us/) | Omarchy menu | The most popular video chat system used in the US. Omarchy wraps Zoom's web client, and Zoom meeting links open straight into it. 40-minute meetings can be held without a paying account |
| [Discord](https://discord.com/) | Omarchy menu | Where most gaming and open source communities hang out, including [Omarchy's own](https://discord.gg/tXFUdasqhY) |

[Spotify](#spotify) is a web app too, on `Super + Shift + M`. The China edition swaps the services that don't work in mainland China for local ones; see [launching apps](#launching-apps).

## Google apps

New installs come with a _Google Services_ launcher in the Omarchy menu. Open it and it's replaced by the web apps below.

Select _Install > Service > Google_ to add Gmail, Calendar, Contacts, Docs, Drive, Meet, Messages, Photos, Sheets, and Slides as web apps. Remove the bundle with _Remove > Service > Google_, or remove individual apps with _Remove > Web App_. _Remove > Preinstalls_ leaves the bundle in place.

Two of them have hotkeys, which open the site whether or not you've installed the bundle: `Super + Shift + Ctrl + G` for Messages and `Super + Shift + P` for Photos.

## Microsoft apps

Select _Install > Service > Microsoft_ to add Outlook, Word, Excel, PowerPoint, Teams, and OneDrive as web apps. Each app has its own launcher and opens directly, using the commercial Microsoft 365 URLs and your existing browser profile. They open in the same frameless windows as Omarchy's other web apps; they do not install the separate Teams for Linux client.

Remove the bundle with _Remove > Service > Microsoft_, or remove individual apps with _Remove > Web App_. You can also install just the apps you want through _Install > Web App_.

### Other Microsoft clouds and work profiles

For a government or sovereign cloud, edit the URL on the `Exec=` line in the relevant launcher under `~/.local/share/applications/`, such as `Microsoft Teams.desktop`, using the URL supplied by your organization. Write any literal `%` in that line as `%%`. Changes apply on the next launch. Running the bundle installer again replaces its launchers with the default URLs.

To keep work sign-ins separate, append a browser data directory to each launcher's `Exec=` line:

```ini
Exec=omarchy-launch-webapp "https://teams.cloud.microsoft/" --user-data-dir=/absolute/path/to/work-browser-profile
```

Replace the example directory with an absolute path of your choice and use the same path for all six launchers to share work sign-ins between them. The web apps use Omarchy's selected supported browser, falling back to Chrome, then Chromium, when the default browser is unsupported.

# Chapter 20: Desktop Apps

These are the graphical apps that come with Omarchy, for the things you'd rather not do in a terminal. Most start from the Omarchy menu (`Super + Space`, then type the name), and the ones you'll use daily have a hotkey of their own. Browsers have [their own chapter](#chapter-18-browsers), as do [web apps](#chapter-19-web-apps) and [terminal apps](#chapter-29-terminal-apps).

## Files and disks

### Files

Files (Folio) is the graphical file manager. `Super + Shift + F` opens it, and `Super + Shift + Alt + F` opens it in the directory your terminal is sitting in, which saves a lot of clicking. `Ctrl + L` lets you type a path, and hitting `Space` on any file previews it at full size without opening it.



Plug in a USB stick or an SD card and it's mounted automatically, so it just shows up in the sidebar. For anything more involved — formatting a drive, checking SMART health, creating partitions — launch _Disks_ from the Omarchy menu (`Super + Space`). SMART is the drive's own health report.

An encrypted drive asks for its password when it's plugged in. To have one unlock on its own:

1. Add a keyfile to it with `sudo cryptsetup luksAddKey /dev/sdX1 <keyfile>`.
2. Find the UUID of the encrypted partition with `lsblk -dno UUID /dev/sdX1`.
3. Put the keyfile at `~/.config/omarchy/drive-keys/<UUID>`, readable only by you (`chmod 600`).

If that keyfile is missing or refused, you're asked for the password as usual.

Double-clicking follows sensible defaults: pictures, videos, and music open in Omaview, PDFs in Document Viewer, Markdown in Omawrite, and plain text in your editor, Plain unless you pick another under _Setup > Defaults > Editor_.

#### Other computers, network shares, and phones

Machines on your [Tailscale](#tailscale-1) network show up in the sidebar of Files by themselves, and open over SFTP. That's the easiest way to reach your own computers.

A Windows share or a NAS takes one command in a terminal first. Omarchy ships with what's needed to mount them, but Files has no button for it:

```
gio mount smb://nas.local/photos
```

It asks for a username and password if the share wants them. The share then appears as a folder under `/run/user/$UID/gvfs/`, which you can open in Files by pressing `Ctrl + L` and typing that path, and pin with `Ctrl + P` so it's one click next time. NFS works the same way with `nfs://server/path`. `gio mount -u smb://nas.local/photos` disconnects it.

An Android phone works the same way over a USB cable. Set the phone to _File transfer_ when it asks what the cable is for, then run `gio mount -li` to see its address (it starts with `mtp://`), mount that with `gio mount`, and its storage appears in the same folder.

iPhones aren't supported over a cable. Use [LocalSend](#localsend) instead, which works with any phone on the same Wi-Fi and needs no cable at all.

#### Opening a file in a different app

To open one file in something other than the default, right-click it in Files (or press `Alt + Enter`) and choose to open it with another app.

Your browser, terminal, and editor are picked under _Setup > Defaults_ in the Omarchy menu, and every app follows that choice.

For any other kind of file, you change the default from a terminal. Say you want PDFs to open in Chrome instead of Document Viewer:

1. Ask what kind of file it is: `xdg-mime query filetype ~/Documents/report.pdf` answers `application/pdf`.
2. Find the app's name: `ls /usr/share/applications ~/.local/share/applications` lists every app as a `.desktop` file, and Chrome's is `google-chrome.desktop`.
3. Put the two together: `xdg-mime default google-chrome.desktop application/pdf`.

`xdg-mime query default application/pdf` shows what's set right now.

### Disktree

When the drive fills up and you have no idea what's eating it, launch [Disktree](https://github.com/tobi/disktree) from the Omarchy menu (`Super + Space`). It shows a graphical treemap of your home directory. Larger blocks take up more space; walk into directories with the keyboard or mouse, mark what should go, and review your selections before removing anything. Run `disktree --disk` to scan the whole disk.

## Writing and office

### Plain

[Plain](https://github.com/omacom/plain) is Omarchy's own dead-simple text editor for config files, with regular keys like `Ctrl + S`, `Ctrl + Z`, and `Ctrl + F`. It's the default editor on new installs, so it's what opens config and text files unless you pick another under _Setup > Defaults > Editor_.



You start Plain with `Super + Shift + N`, or as _Text Editor_ via the Omarchy menu (`Super + Space`).

### Omawrite

[Omawrite](https://github.com/omacom-io/omawrite) is Omarchy's own dead-simple Markdown writing app. No vaults, no plugins, just you and the words.

You start Omawrite with `Super + Shift + W`.

### Obsidian

[Obsidian](https://obsidian.md/) is a free and highly extensible note taking application that uses simple Markdown files for storage.

Obsidian is free for all purposes, including personal, commercial, and non-profit use. It also offers a [commercial add-on for syncing](https://obsidian.md/sync) with mobile apps on iOS and Android (see [pricing](https://obsidian.md/pricing)).

You start Obsidian with `Super + Shift + O`. To have it follow your Omarchy theme, select the Omarchy theme via _Appearance > Themes_ inside the app.

### LibreOffice

[LibreOffice](https://www.libreoffice.org/) is a complete office package with word processor, spreadsheet, presentations, drawing application, and more. It's compatible with files from Microsoft Office, so this is a great way to be able to open those Word documents.

You start LibreOffice via the Omarchy menu (`Super + Space`).

### Hype

[Hype](https://github.com/omacom/hype) is Omarchy's own presentation app. Your deck is a single Markdown file with its images and videos beside it: write each slide below a live preview, drag slides into order, then present fullscreen or export to PDF and PowerPoint. It even picks up your Omarchy theme.



You start Hype via the Omarchy menu (`Super + Space`). Press `?` inside it to see every hotkey.

### Signed

[Signed](https://github.com/omacom/signed) is Omarchy's own way to sign PDFs and fill them in. Put your saved signature, text, and today's date anywhere on a page, then save a signed copy beside the original. See [Filling out PDFs](#chapter-21-filling-out-and-signing-pdfs) for how.



You start Signed via the Omarchy menu (`Super + Space`), or open a PDF with it from the file manager.

## Pictures, video and music

### Omaview

[Omaview](https://github.com/omacom/omaview) is Omarchy's own picture viewer and media player: one window for your photos, videos, and music. Open a photo and the arrow keys step through the rest of its folder, `N` and `P` do it for anything, and `Ctrl + M` shows the whole folder as a grid. It shows HEIC, AVIF, and JPEG XL photos too, and picks up where you left off in anything long.



Press `F` for fullscreen, `E` to edit a picture in Omasnap or trim a video in Omacut, `Ctrl + P` to print a picture, and `Delete` to move a file to the Trash (`Ctrl + Z` brings it back). Press `?` inside it to see every hotkey.

You start Omaview as _Media Viewer_ via the Omarchy menu (`Super + Space`), or just double-click a picture, video, or song in the file manager.

### Omacut

[Omacut](https://github.com/omacom-io/omacut) is Omarchy's own video trimmer. When all you need is to cut the start and end off a clip, it beats firing up a full video editor.

You start Omacut via the Omarchy menu (`Super + Space`).

### Monologue

[Monologue](https://github.com/omacom/monologue) is Omarchy's own webcam recorder. Choose your camera and microphone once, then press `Space` to record, and again to pause and resume the same take. It always records at your camera's highest resolution, with a live microphone meter so you can check your levels before you start.

Stop the take and it opens right away in a built-in editor. Double-click a clip to split it, drag the handles to trim each piece, and remove the parts you don't want. Then save it as an MP4. Your original recording is kept until you discard it, so you can always come back and cut it differently.

You start Monologue via the Omarchy menu (`Super + Space`).

### Fantasi

[Fantasi](https://github.com/omacom/fantasi) makes pictures, video clips, and songs on your own machine with Omarchy's [local models](#local-models). Describe a picture and watch it appear, then change it by saying what should change.



You start Fantasi via the Omarchy menu (`Super + Space`).

### Flowtunes

[Flowtunes](https://github.com/omacom/flowtunes) plays endless music in the genre you pick, made on your own machine by the local music model.



You start Flowtunes via the Omarchy menu (`Super + Space`).

## Sharing and messaging

### LocalSend

[LocalSend](https://localsend.org/) lets you send files to other devices on the same network running the app, like Apple's AirDrop. It's cross-platform, though, so you can send files to and from Windows, macOS, Android, iOS, and of course Linux.

You can open the Share menu on `Super + Ctrl + S` or under _Trigger > Share_ in the Omarchy menu. It gives you four options:

- **Clipboard** sends whatever you've copied as a text file. Great for getting a link or a snippet onto your phone without emailing yourself.
- **File** opens a file picker where you can select several at once.
- **Folder** sends an entire directory.
- **Receive** opens LocalSend proper so another device can send something to you.

The same thing works from the terminal with `omarchy share clipboard`, `omarchy share file [path]`, and `omarchy share folder [path]`. Leave the path off and you get the picker.

You can also send straight from the file manager: right-click any selection in Files and share it with LocalSend.

Omarchy's firewall is closed by default except for LocalSend's port, so this works out of the box on a fresh install. See [security](#chapter-49-security).

### Signal

[Signal](https://signal.org/) is the pioneer of end-to-end encrypted messaging, and a great communication option for anyone who'd prefer not to go through one of the big tech conglomerates.

You start Signal with `Super + Shift + G`. It's not part of the base install, so the first time you hit that, Omarchy will offer to install it for you (it's also under _Install > Service_ in the Omarchy menu).

## Utilities and games

### Omacalc

[Omacalc](https://github.com/omacom-io/omacalc) is Omarchy's own calculator, which opens in a floating window.

You start Omacalc with `Super + Shift + Q` (or the calculator key, if your keyboard has one).

### Aether

[Aether](https://github.com/bjarneo/aether) is a theming application that can extract colors from a background image and turn them into a complete, cohesive theme. It's the easiest way to [make your own theme](#chapter-43-making-your-own-theme).

You start Aether via the Omarchy menu (`Super + Space`).

### Game Vibes

Game Vibes, in the Omarchy menu (`Super + Space`), is where Omarchy's little games live. Each is a single web page that follows your theme:



- **Checkmate** is a 3D chess game against a friend or the built-in opponent.
- **Cards** is Klondike solitaire.
- **Death Wish** is a pixel-precise platformer of ten rooms full of spikes and saws.
- **Neon Swarm** is an arcade shooter.

Game Vibes opens full screen: `Super + F` makes it a window, and `Super + W` closes it.

| Key | Function |
| --- | --- |
| Arrows and `Return` | Pick a game |
| `Esc` from a game's title screen, or `Q` while it's paused | Come back to the list |
| `N` in the list | Start a new game with your [agent](#chapter-32-ai-agents) |
| `T` in the list | Switch the launcher's theme: Cracktro, Synthwave, Arcade, or Terminal |
| `V` on a game | Open it with the agent chat beside it and keep working on it live |

The games you make with an agent show up here too: choose _Vibe Studios > Game_ in the agents panel and describe one, or name a game already in Game Vibes to keep working on it. The agent copies it into `~/Games/vibes`, where it's yours to change, and opens it when it's done. You can make that copy yourself with `omarchy games vibes copy <game>`.

A game someone else shares installs like a theme: choose _Install > Gaming > Game Vibes_ and paste its git address, or run `omarchy games vibes install <git-repo-url>`. _Remove > Gaming_ takes one out again, and _Update > Game Vibes Games_ fetches new versions. Games use the copy of three.js that comes with Omarchy, so they play without a connection.

# Chapter 21: Filling Out and Signing PDFs

Double-click a PDF and it opens in Document Viewer, the basic PDF reader Omarchy ships with. Document Viewer can fill out PDFs that have been set up as forms, but nothing else.

For a PDF that isn't a form, or one you need to sign, use [Signed](https://github.com/omacom/signed). Start it from the Omarchy menu (`Super + Space`), or right-click the file, select _Open With..._, and pick Signed.

## Adding text and dates

Press `T` to type text and `D` to put down today's date. Both land where your mouse pointer is. Drag anything to move it, drag its corner to make it bigger or smaller, and double-click text to change it.

## Signing

You'll need a picture of your signature: a scan, or a well-lit photo of it on white paper.

1. Open the _Signature_ menu (`Shift + S`) and choose _Add signature..._.
2. Pick the picture and give it a name. Signed removes the paper and keeps the ink.
3. From then on, press `S` to put your signature under the mouse pointer.

## Saving

Use _Save signed copy..._ (`Ctrl + S`) to save the filled-out PDF beside the original, which is never changed. Press `?` inside Signed to see every shortcut.

# Chapter 22: Commercial Apps & Services

Omarchy is mostly focused on providing free, open source software, but it's not religious about it. Sometimes the best solution is a commercial offering, and that's just fine. Here are some of the options Omarchy provides an easy installation for. Most are under _Install > Service_ in the Omarchy menu (`Super + Space`).

## 1Password

Keeping your passwords in a password manager is a best practice. Doubly so if you're working with a team. And [1Password](https://1password.com/) is a great solution, which also comes with a command line tool for integrating key lookups in scripts.

You start 1Password with `Super + Shift + /`. If it isn't installed yet, that hotkey kicks off the installation first (you can also use _Install > Service > 1Password_ from the Omarchy menu). The installer also brings the 1Password command line tool and sets up the 1Password extension for Chrome and Chromium; restart your browser to load it.

## Bitwarden

[Bitwarden](https://bitwarden.com/) is the open source alternative in the password manager space, with a free tier that covers most personal use. Install it with _Install > Service > Bitwarden_ from the Omarchy menu, which brings along the Bitwarden command line tool as well.

## Spotify

[Spotify](https://spotify.com/) is the world's most popular streaming music service. Omarchy ships it as a [web app](#chapter-19-web-apps), which gives you the full player, media keys, and Spotify Connect, but not offline downloads. Start it with `Super + Shift + M`.

## Slack

[Slack](https://slack.com/) is where a lot of teams do their chatting, both inside the company and with outside collaborators. Install it with _Install > Service > Slack_ from the Omarchy menu, and it'll open as soon as it's ready.

## Notion

[Notion](https://www.notion.com/) is a workspace for notes, docs, and projects. Install its desktop app with _Install > Service > Notion_ from the Omarchy menu.

## WeChat

[WeChat](https://www.wechat.com/) is the messaging app most of China runs on, for chatting, calls, and staying in touch with anyone who lives there. Install Tencent's official Linux client with _Install > Service > WeChat_ from the Omarchy menu, and it'll open as soon as it's ready. It's only available on x86 computers.

## Dropbox

[Dropbox](https://www.dropbox.com/) is a great way to sync files between machines while keeping a backup in the cloud. To set it up, select _Install > Service > Dropbox_ from the Omarchy menu. It adds a Dropbox icon to the top bar: click it to log in, then use the same panel to check your storage and open recently synced files.

## Tailscale

[Tailscale](https://tailscale.com/) is a mesh VPN: it joins all your computers and servers into one private network, your tailnet, so they can reach each other securely over the internet. To set it up, select _Install > Service > Tailscale_ from the Omarchy menu.

It gets a [panel in the top bar](#tailscale-and-dropbox), a web app for the admin console, and Taildrop for sending files between your machines. See [networking](#chapter-36-networking).

## ONCE

[ONCE](https://once.com/) is 37signals' line of software you buy once and run on your own server, like the Campfire chat system. Select _Install > Service > ONCE_ from the Omarchy menu to install it, which enables its background service and drops you into the ONCE terminal interface to take it from there.

## NordVPN

[NordVPN](https://nordvpn.com/) is a standard VPN service that lets your internet traffic come out in most regions around the world. To set it up, select _Install > Service > NordVPN_ from the Omarchy menu. After the reboot it asks for, run `nordvpn login` to authenticate.

# Chapter 23: Gaming

Omarchy isn't just for _pRoDUcTiVItY_, it's also for having fun, and what's more fun than gaming? Thanks to Valve's incredible work on [the Proton compatibility layer](https://en.wikipedia.org/wiki/Proton_(software)), which lets Windows games run on Linux, there are now tens of thousands of playable modern games here. Oh, and did you know that the [Steam Deck](https://store.steampowered.com/steamdeck/) actually runs Arch!

Every gaming installer lives under _Install > Gaming_ in the Omarchy menu (`Super + Space`), and _Remove > Gaming_ undoes any of them. Once installed, you start each one by typing its name there, like any other app.

| Installer | What it's for | Machines |
| --- | --- | --- |
| [Steam](#steam) | Your Steam library, with Windows games running through Proton | All |
| [Epic Games](#epic-games) | The Epic Games Launcher, including Fortnite | x86 only |
| [Battle.net](#battlenet) | Diablo, Starcraft, World of Warcraft | x86 only |
| [Lutris](#lutris-windows-games) | Windows games from stores like EA and Ubisoft Connect | x86 only |
| [Heroic Launcher](#heroic-launcher) | GOG, Amazon Prime Gaming, and your Epic library | x86 only |
| [RetroArch](#retroarch) | Emulation of the classic systems | All |
| [Minecraft](#minecraft) | Minecraft | x86 only |
| [Xbox Cloud Gaming](#xbox-cloud-gaming) | Cloud streaming from Microsoft | All |
| [NVIDIA GeForce NOW](#nvidia-geforce-now) | Cloud streaming from NVIDIA | x86 only |
| [Moonlight](#moonlight-game-streaming-from-a-pc) | Streaming from your own gaming PC | All |
| [Xbox Controllers](#xbox-controllers) | A fix for wireless controllers that won't pair | All |

While a game has focus, the mouse cursor gets out of the way: it hides after a couple of seconds of sitting still, and comes back when you move the mouse. Handy when you play with a controller.

## Steam

Install [Steam](https://store.steampowered.com/) with _Install > Gaming > Steam_.

Note that Steam can take 10-20 seconds to start up, and it's not going to provide any visual feedback that it's loading.



## Epic Games

Install the [Epic Games Launcher](https://launcher.epicgames.com/) with _Install > Gaming > Epic Games_.

### Fortnite

Fortnite runs on Omarchy in Epic's Linux beta, on Intel and AMD PCs with Secure Boot set up:

1. Set up [Secure Boot](#secure-boot).
2. Install the Epic Games Launcher, sign in, and install Fortnite.
3. Start Fortnite and follow any Easy Anti-Cheat prompts.

Tournaments aren't available in the Linux beta yet. See [Epic's Linux beta FAQ](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta).

## Battle.net

Install [Battle.net](https://eu.shop.battle.net/en-us) with _Install > Gaming > Battle.net_. This gives you titles like Diablo, Starcraft, and World of Warcraft as a standalone install running under GE-Proton (a community build of Proton), so no Steam, Lutris, or Heroic is needed.



## Lutris (Windows games)

Install [Lutris](https://lutris.net/) with _Install > Gaming > Lutris_. Lutris is the way to play Windows games from stores like EA and Ubisoft Connect that don't have their own installer here.

Installation is a little janky and looks like nothing is happening at times. Just be patient, it's working in the background.

## Heroic Launcher

Install the [Heroic Launcher](https://heroicgameslauncher.com/) with _Install > Gaming > Heroic Launcher_. Heroic is an open-source launcher for games from GOG and Amazon Prime Gaming, and it can run your Epic Games library too.

Like Lutris, it can feel slow and janky while installing games. Give it time.

## RetroArch

Install [RetroArch](https://www.retroarch.com/) with _Install > Gaming > RetroArch_. It comes with the full set of libretro cores (the emulators themselves), so all the classic systems are covered.

RetroArch is fully preconfigured with the beautiful CRT Royale shader for that perfect retro look. Its menu is a pixel-art sunset over a neon grid, drawn in the colors of your current theme, with box art next to each game once you've scanned your ROMs. Switch themes and the menu follows the next time you start RetroArch.

To get going:

1. Drop your BIOS files into `~/Games/bios` and your ROMs into `~/Games/roms`.
2. Launch RetroArch by pressing `Super + Space` and typing `retro`.
3. Scan the `~/Games/roms` directory and you're ready to play.

You can also give a favorite game its own entry in the Omarchy menu with _Install > Gaming > RetroArch Game Launcher_, which lets you pick a core and a ROM, and jump straight into the game from `Super + Space`.



## Minecraft

Install Minecraft with _Install > Gaming > Minecraft_.

Like Steam, it can take a while after logging in or starting up for the next screen to appear, and you're not going to get any feedback while you're waiting.



## Xbox Cloud Gaming

Install the Xbox Cloud Gaming web app with _Install > Gaming > Xbox Cloud Gaming_. It's "just" a web app for the service, but it's quick to start and runs great at 1080p.

Where the service is available, Fortnite streams for free with a Microsoft account, and Game Pass plans with cloud play open up the rest of the catalog.



## NVIDIA GeForce NOW

Install the cloud-gaming service [NVIDIA GeForce NOW](https://www.nvidia.com/en-us/geforce-now/) with _Install > Gaming > NVIDIA GeForce NOW_. Another great way to play titles that aren't available natively on Linux.



## Moonlight (Game streaming from a PC)

Install the [Moonlight client](https://github.com/moonlight-stream/moonlight-qt) with _Install > Gaming > Moonlight_, and you can stream games from a Windows PC running [Sunshine](https://app.lizardbyte.dev/Sunshine/).

If both machines are wired, the stream feels local. Set native resolution, 120Hz, and maximum bitrate, and you can play Windows-only games like Valorant or Call of Duty from your Omarchy desktop.

You can also turn an Omarchy machine into the host by running `omarchy install service sunshine`, which installs Sunshine and opens the Moonlight streaming ports for your LAN and Tailscale.

## Laptops with two GPUs

Some gaming laptops, like the ASUS ROG Zephyrus G14, have both a power-sipping integrated GPU and a dedicated one for games. On those, the Omarchy menu has a switch under _Trigger > Hardware_ (`Super + Ctrl + H`):

- _Switch to iGPU_ uses the integrated GPU only, and keeps the dedicated one off. That's the one for battery life.
- _Switch to dGPU_ goes back to hybrid mode, where the dedicated GPU is available for games.

Only the one you're not in is shown. Picking it asks you to confirm, then reboots, since the change only takes effect on a fresh start. The first time, it also installs the `supergfxctl` tool that does the switching.

From a terminal, `omarchy device gpu hybrid` does the same. On a machine with one GPU, the entry isn't in the menu at all.

## Xbox Controllers

Xbox controllers just work. Plug one in with a USB cable, or pair it over Bluetooth (`Super + Ctrl + B`).

If a wireless controller keeps flashing after pairing, run _Install > Gaming > Xbox Controllers_ if it's there, then forget the controller and pair it again. Other Bluetooth devices may need pairing again too.

If you've installed another kernel or held Omarchy's kernel back from updates, _Install > Gaming > Xbox Controllers_ adds Bluetooth support that only works with [Secure Boot](#secure-boot) off. To switch to the signed driver, go back to just Omarchy's kernel, let it update, then run `omarchy install gaming xbox-controllers`.

# Chapter 24: Windows VM

When there's a Windows program you absolutely must have, like Microsoft Office, you can run Windows 11 in a virtual machine (VM) right on your Omarchy desktop. It's meant for regular applications: there's no GPU passthrough, so it's not suitable for gaming or video editing. It's available on x86_64 and aarch64 machines (installing Windows 11 on Arm on aarch64, including Apple Silicon Macs running Omarchy).

## Installing

Before you start, check two things:

- **Virtualization.** Your machine needs KVM, the virtualization built into Linux, which most machines support. On x86_64 it's sometimes switched off in the BIOS; on aarch64 Linux must boot with access to hypervisor mode (EL2). The installer will tell you if KVM isn't available.
- **Disk space.** You need whatever you give Windows, plus about 10GB for the image itself.

Then:

1. Pick _Install > Windows_ from the Omarchy menu (`Super + Space`).
2. Answer how much RAM, how many CPU cores, and how much disk to hand over (64GB or more is the sensible floor).
3. Pick a Windows username and password. Leave those blank and you get `docker` / `admin`.
4. Wait for the download. 10-15 minutes is normal, and you can follow the progress in the browser at `http://127.0.0.1:8006`. The browser prompts for the same username and password before opening the console.



## Using it

Once it's installed, launch _Windows_ from the Omarchy menu (`Super + Space`). That starts the VM if it isn't already running and connects you to it full screen over RDP, Windows' own remote desktop protocol. Give it 15-30 seconds on a cold start.

The session carries sound, your microphone, and a shared clipboard, so copying text between Linux and Windows just works. The resolution follows your window, and Omarchy passes your display scaling through, so it's not a blurry mess on a HiDPI screen.

When you close the window, the VM shuts down automatically. If you'd rather leave it running, say you've got something working away in there, launch it with `omarchy windows vm launch --keep-alive` instead.

The rest of the controls are on the same command:

```bash
omarchy windows vm status    # is it running?
omarchy windows vm stop      # shut it down
omarchy windows vm launch    # start and connect
```

## Sharing files

The directory `~/Windows` in your home directory is automatically shared with the VM. Put files there if you want them accessible to Windows. The VM's own virtual disk lives in `~/.windows`.

Windows can reach nothing else on your file system, so you're safe from anything nasty on the Windows side. Nothing on your network can reach Windows either: its ports only answer on localhost, and the web console on port 8006 asks for the Windows username and password, so another local account can't drive the VM.

Both folders can be symlinks to directories you own, which is handy when you want the virtual disk on a bigger drive. The installer measures free space on the filesystem that actually holds `~/.windows`. Keep the two as separate directories, and don't put one inside the other: removal empties the disk directory and keeps the shared one, and Omarchy refuses to remove anything if it can't tell the two apart.

## Licensing

The version installed is Windows 11 Pro, unactivated. You'll need your own license key to use the gated features.

If this computer shipped with Windows, the OEM key is still in firmware even after installing Omarchy. Print it with `omarchy windows key`. That key is bound to this machine. It will activate Windows reinstalled on this hardware, but it usually will not activate the VM.

## Changing or removing it

To change the resource allocation later, run `omarchy windows vm install` in a terminal, which rewrites the VM's configuration from your answers.

The VM's Docker Compose file lives at `/var/lib/omarchy/windows/docker-compose.yml` and is owned by root, so a process running as you can't rewrite it. If you need to hand-edit it (for example to mount a USB device), edit it with `sudo` and see all the options on [the Dockur Windows project](https://github.com/dockur/windows).

To get rid of the whole thing, use _Remove > Windows_ from the Omarchy menu. That deletes the VM's disk in `~/.windows` and everything installed inside Windows, so copy anything you need out of the VM first. Your shared `~/Windows` folder is left alone.

# Chapter 25: Terminal

The terminal is where you type commands, and in Omarchy you'll use it a lot. You start a new one using `Super + Return`.

[Foot](https://codeberg.org/dnkl/foot) is the default terminal for Omarchy. It's fast, lightweight, and compatible with even old computers. It does not, however, support native tabs or splits.

If you use [Tmux](#tmux), you may not mind, but if not, Omarchy fully supports _Alacritty_, _Ghostty_, and _Kitty_ as options as well. Pick your preference under _Install > Terminal_ in the Omarchy menu. `Super + Return` will automatically point to whichever terminal you've installed that way, and you can switch between installed terminals under _Setup > Defaults > Terminal_.

## Tmux

Tmux splits one terminal into panes and windows (aka tabs), and keeps them running in a session after you close the terminal. It works the same regardless of your terminal, and even on remote hosts, so when you're SSH'ing into a server, you can use the same approach.

`Super + Alt + Return` opens Tmux in a fresh terminal. The first time, it starts a session called Work. Closing that terminal doesn't end the session, and the same hotkey drops you right back into it.

Most Tmux hotkeys start with the prefix key: press `Ctrl + Space`, let go, then press the next key. So `Ctrl + Space` then `s` shows all your active sessions.

Omarchy ships with an ergonomically-optimized Tmux configuration, which has a lot of hotkeys to learn, so keep [the cheatsheet handy](#tmux) (`Super + Alt + K` shows it on screen).

## Tmux layout functions

Because Tmux is programmable, a single command can build a whole layout. Omarchy ships with four functions for common developer layouts. Run them inside a Tmux session. The short list is in [shell functions](#dev-layouts).

`tdl [agent]` starts a three-way split IDE-like interface with your editor on the left, your chosen [AI agent](#chapter-32-ai-agents) on the right (like `c` for opencode or `cx` for Claude or `codex` for OpenAI), and then a terminal at the bottom.

The editor is whatever `$EDITOR` points to, so pick Neovim (or another terminal editor) under _Setup > Defaults > Editor_ first. Plain, the default on new installs, opens in its own window instead of the pane.

So `tdl c` would start this (or just `ic`):



You can also start a second agent with `tdl c cx` (opencode + claude) (or just `icx`):



There's also `tds`, which starts a four-way square with Neovim top left, a live diff watcher top right, a terminal bottom left, and opencode bottom right. It needs Hunk from _Install > CLI_ and OpenCode from _Install > AI > CLI_.

You can also start this layout configuration for every subdirectory in the current directory using `tdlm [agent]`, then navigate using `Alt + 1/2/3/4/5/...`:



Finally, you can start a swarm of agents using `tsl [panes] [command]`. So `tsl 4 c` will give you a four-way grid of opencode agents:

# Chapter 26: Prompt

The prompt is the bit of text your terminal shows in front of every command you type. Omarchy ships with a minimal [Starship](https://starship.rs/) prompt by default. That's how I like to keep my prompt. I don't need to know the user, because it's always me, and I don't need to know the time, because it's always at the top.



If you want more information or style, change the [Starship](https://starship.rs/) configuration in `~/.config/starship.toml`. There's a lot you can do. Just don't go overboard (or do go overboard, do whatever you want, it's your computer!)

# Chapter 27: Shell Tools

In addition to the standard Linux tools, Omarchy also ships with a bunch of enhanced tools for the shell, the command line you type at in the terminal. Here are the key ones.

| Tool | What it does |
| --- | --- |
| `ff` (fzf) | Fuzzy-find files |
| `cd` (Zoxide) | Jump to directories you've been in |
| `rg` (ripgrep) | Search the contents of files |
| `ls` (eza) | List directories |
| `fd` | Find files by name |
| `bat` | Show a file with syntax highlighting |
| `tldr` | Short examples for any command |
| `yt-dlp` | Download video |
| `try` | Keep programming experiments in order |

## fzf

[fzf](https://junegunn.github.io/fzf/) gives you fuzzy finding of files via the `ff` alias. Go to any directory, type `ff`, and you'll be able to fuzzy find your way to any file in that tree, while seeing a preview of the files you're narrowing down on the right-hand side.

You can use `Ctrl + R` to use fzf to fuzzy find through your command history.

Neovim has the same kind of fuzzy file finder built in on `Space Space`.

The full manual can be found via `man fzf`.

## Zoxide

[Zoxide](https://github.com/ajeetdsouza/zoxide) is a replacement for cd. It remembers the directories you've been in, so you can more easily jump to them next time. Say you do `cd ~/.config/omarchy` once. Next time, you can just do `cd omarchy` (or even just `cd oma`), and Zoxide will take you directly there.

The full manual can be found via `man zoxide`.

## ripgrep

[ripgrep](https://github.com/BurntSushi/ripgrep) searches the contents of files by using `rg <pattern> <path>`, like `rg Controller app/` to find all mentions of `Controller` in the directory app.

This tool is also used by Neovim when you type `Space S G`.

The full manual can be found via `man rg`.

## eza

[eza](https://eza.rocks/) is a replacement for ls. It gives you directory listings with more information, color, and icons. By default, eza has been aliased as ls. You can also use `lt` to get a listing of two-deep levels of nesting. `lsa` gives you a listing including hidden files. And `lta` a nested listing with hidden files.

The full manual can be found via `man eza`.

## fd

[fd](https://github.com/sharkdp/fd) is an easier to use replacement for `find`. Use `fd person.rb` to find a file called `person.rb` within the current tree. `fd person.rb /` will search the entire file system. `fd person.rb / -H` searches the entire file system, including hidden directories.

The full manual can be found via `man fd`.

## bat

[bat](https://github.com/sharkdp/bat) is `cat` with syntax highlighting, line numbers, and paging. Run `bat somefile.rb` and you'll see why it's hard to go back. It's also quietly doing work for you elsewhere: it's what colors your man pages (the manuals you open with `man`), and what renders the previews in `ff`.

The full manual can be found via `man bat`.

## tldr

[tldr](https://tldr.sh/) is the antidote to man pages that open with three screens of history before showing you a single example. `tldr tar` gives you the handful of invocations you actually wanted.

## yt-dlp

[yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads video from YouTube and hundreds of other sites. `yt-dlp <url>` grabs the best quality available into the current directory.

The full manual can be found via `man yt-dlp`.

## try

[try](https://github.com/tobi/try) makes it easy to manage programming experiments with date-stamped directories. All experiments live in `~/Work/tries` and you can access them via `try`.

## Project bin directories

Omarchy does not add a project's `bin/` directory to `PATH` automatically. Run trusted project-local tools with an explicit relative path, such as `bin/rails` or `./bin/dev`.

# Chapter 28: Shell Functions

Omarchy comes with a set of shell functions: short commands you type in the terminal that simplify common tasks and wrap up convoluted parameter calls.

## Compression

- `compress [file/dir]`: Create a tar.gz archive from the file/dir.
- `decompress [file.tar.gz]`: Expand a tar.gz file.

## Drives

- `iso2sd [image.iso]`: Create a bootable drive on an SD card using the referenced iso file and picking the drive interactively.
- `format-drive [device] [name]`: Format an entire disk with a single exFAT partition (which works on Windows and macOS too). Run it without arguments to see the available drives. Be careful!

## Dev layouts

Instant multi-pane development layouts for Tmux. See [Tmux layout functions](#tmux-layout-functions-1) for what each one looks like.

- `tdl [ai]`: Create a Tmux Dev Layout with your editor, an AI agent, and a terminal. Use the agent aliases, like `tdl c` for opencode or `tdl cx` for Claude Code, or pass a second agent to run both, like `tdl c cx`. Set a terminal editor like Neovim under _Setup > Defaults > Editor_ to get it in the left pane; Plain opens in its own window.
- `tds`: Create a Tmux Dev Square with Neovim, diff watching (via `hunk diff --watch`), terminal, and opencode. Install Hunk from _Install > CLI_ and OpenCode from _Install > AI > CLI_ first.
- `tdlm [ai]`: Create a `tdl` window for every subdirectory in the current directory.
- `tsl [count] [command]`: Create a swarm of panes tiled in a grid, all running the same command (great for AI agents).

The same layouts are available for [Herdr](#herdr) as `hdl`, `hds`, `hdlm`, and `hsl`.

## Git worktrees

A worktree is a second checkout of the same repository in its own directory, so you can work on two branches at once.

- `ga [branch]`: Create a new worktree and branch next to the current repository and jump into it.
- `gd`: Remove the current worktree and its branch (asks for confirmation first).

## Rsync watchers

- `rsw [source] [destination]`: Start a background watcher that rsyncs source to destination whenever anything changes. The destination can be a remote host, like `rsw ~/Work/app nyc-dev:Work/app`.
- `lsw`: List all active watchers.
- `dsw`: Stop all active watchers.

## SSH port forwarding

Ideal for doing web development with localhost secure-context privileges against a remote box.

- `fip`: Forward one or more ports from a remote host to localhost via SSH.
- `dip`: Disconnect one or more forwarded ports.
- `lip`: List all active SSH port forwards.

Say you start a dev server on port `3000` on a machine accessible as `nyc-dev`, then you can run `fip nyc-dev 3000` to forward that port, so `localhost:3000` actually reaches `nyc-dev:3000`, but without the need for SSL certificates to establish the secure context needed for testing web sockets or the like.

## SSH reconnection

`ssh` itself is wrapped in a function that cleans up the terminal if a connection dies while a remote Tmux, Herdr, or editor has claimed it, and then automatically reconnects when an interactive session drops (`Ctrl + C` stops the retry loop).

# Chapter 29: Terminal Apps

A TUI (terminal user interface) is a full-screen app that runs inside the terminal and is driven from the keyboard. Omarchy leans on them because they're fast, they follow your theme, and they work the same over SSH. These are the ones that come installed.

## Lazygit

[Lazygit](https://github.com/jesseduffield/lazygit) is a delightful alternative to something like the GitHub Desktop application, and it runs inside the terminal.

You can run it directly, by going to any directory managed by Git and running `lazygit`. Or you can run it inside [Neovim](#chapter-30-neovim) where it can be started with `Space G G`.

You hop between the different panes using `Tab`. In the Files pane, you select files for staging using `Space`, and then you can create a new commit using `c`. You can see all the commands available using `?`.

## Btop

[Btop](https://github.com/aristocratos/btop) is a beautiful resource manager that shows memory, CPU, disk, and network usage. It also lists all active processes, and allows you to manage them.

Omarchy calls it Activity Monitor (the Task Manager, if you're coming from Windows), and you start it from the app launcher or by hitting `Super + Shift + T`. It opens as a floating window, which you can tile with `Super + T`.

## Herdr

[Herdr](https://herdr.dev) is a terminal workspace manager made for running coding [agents](#chapter-32-ai-agents). It gives you workspaces, tabs, and panes, and keeps them all running in a persistent session you can detach from and come back to later, much like [Tmux](#tmux-1).

You start it (or reattach to your existing session) from the app launcher or with `Super + Ctrl + Return`. Omarchy ships a Herdr configuration that mirrors its Tmux config, so the prefix key is `Ctrl + Space` here too. You can browse all the hotkeys with `Super + Ctrl + K`.

## Fastfetch

[Fastfetch](https://github.com/fastfetch-cli/fastfetch) shows system information, like kernel version, uptime, theme, CPU, memory, and more. It's a successor to the popular neofetch tool.

Omarchy has packaged this as _System > About_ in the Omarchy menu (`Super + Space`).

## Cliamp

[Cliamp](https://www.cliamp.stream/) is a retro terminal music player inspired by Winamp 2.x, complete with built-in radio stations for lo-fi beats. Launch it with `Super + Shift + Alt + M`, or from the Omarchy menu under _Apps_. Press `?` for the full list of keys.

## What about Wi-Fi and Bluetooth?

You won't find TUIs for Wi-Fi and Bluetooth. Those jobs belong to the panels in [the top bar](#the-panels). Click the Wi-Fi icon in the top bar (or hit `Super + Ctrl + N`) to see networks and connect, and click the Bluetooth icon (or hit `Super + Ctrl + B`) to pair and connect devices. See [networking](#chapter-36-networking) for more.

## Adding your own

Any terminal program can get the full app treatment. Go to _Install > TUI_ in the Omarchy menu (`Super + Space`), give it a name, a launch command, a window style, and an icon, and it'll show up in the app launcher like any other application. You can remove it again under _Remove > TUI_.

# Chapter 30: Neovim

[Neovim](https://neovim.io/) is a keyboard-driven text editor that runs in the terminal. It's not the default editor on new installs (that's [Plain](#plain)), but it comes installed with a complete setup, the `omarchy-nvim` package, that's been lovingly tuned to showcase the best of what's possible out of the box. Without you having to write a single line of configuration! It's built on [LazyVim](https://www.lazyvim.org/), a distribution of Neovim plugins and configurations. It's awesome.

Neovim is a modern implementation of [the vi editor](<https://en.wikipedia.org/wiki/Vi_(text_editor)>) created by Bill Joy all the way back in 1976. It's a modal editor where insert mode and command mode are separated, and it's a bit of a superpower once you learn even just a subset of the incredibly deep key command set. But it's also quite the learning curve!

## Starting Neovim

It's usually easiest to drive Neovim from the terminal by navigating to the directory you wish to work in and typing `n`. The `n` is the alias for `nvim`, which will open the present directory by default. You can open a single file with `n myfile.txt`.

`Super + Shift + N` launches your default editor, which is Plain on new installs. Pick Neovim under _Setup > Defaults > Editor_ to have it launch Neovim instead.

## Learning vim

If you're totally new to vim-style editing, I recommend you check out [ThePrimeagen's Vim As Your Editor series](https://www.youtube.com/watch?v=X6AR2RMB5tE&list=PLm323Lc7iSW_wuxqmKx_xxNtJC_hJbQ7R) on YouTube. That'll teach you the basics. Just know that unlike more familiar mainstream editors, it's going to take you longer to get basic proficiency with vim. But once you do, the payoff is also larger.

If you want to pick up the basic vim language, I've written about [the three-part syntax](https://world.hey.com/dhh/wonderful-vi-a1d034d3) and how to pull off those sick combo moves!

Neovim is basically infinitely configurable. If you really want to go nuts, you can create your own Neovim configuration from scratch. There's a great course from [Typecraft on setting up Neovim from scratch](https://www.youtube.com/watch?v=zHTeCSVAFNY). And [ThePrimeagen has one as well](https://www.youtube.com/watch?v=w7i4amO_zaE).

## LazyVim Basics

I'm not going to teach you vim in this short introduction, but I can show you a few basics of LazyVim, and how to get around.

First, Neovim has the idea of the leader key. That's basically the gateway to all the commands. LazyVim has set that to `Space`. So just press that, wait a second, and you'll see a bunch of options explained inline.

Here are some basic commands I use all the time:

- `Space Space` - Fuzzy-find any file in the current directory.
- `Space S G` - Search all files using grep with a preview.
- `Space E` - Toggle the file tree on/off.
- `Ctrl + W W` - Hop from the file tree to the editor and back.
- `Shift + H` - Move left between the open tabs (vim calls them buffers).
- `Shift + L` - Move right between the open tabs.
- `Space B D` - Close a tab.
- `Space B O` - Close all other tabs but the current.
- `Space G G` - Launch LazyGit in a floating pane from the current directory.
- `Space U W` - Toggle soft wrap.

While you're in the file tree (`Space E` to reveal, `Ctrl + W W` to hop over there), you can add a new file with `a` or a new directory with `A`. Press `?` while in the tree to see all commands.

You can see all the possible commands on [the LazyVim Keymaps page](https://www.lazyvim.org/keymaps), and the ones above are in the [hotkeys](#neovim-w-lazyvim) reference too.

## Using Neovim for sudo edits

If you need to edit files that you can only change as the administrator (root), run `sudoedit /etc/sudoers.d/00-sudo-only-file`. It opens your default editor, so set Neovim under _Setup > Defaults > Editor_ if you want it there with all your plugins.

# Chapter 31: Development Tools

Omarchy is made for programming. This chapter covers the editors, language environments, Docker, and Git tools that are either installed already or one pick away in the Omarchy menu.

## Alternative Editors

Omarchy ships with [Plain](#plain) as the default editor on new installs and [Neovim](#chapter-30-neovim) preinstalled, but if you'd like something a bit more mainstream and familiar, open the Omarchy menu (`Super + Space`) and see the options under _Install > Editor_: VSCode, Grok Build (formerly Cursor), Zed, Sublime Text, Helix, Vim, and Emacs.

If you don't find what you're looking for, check _Install > Package_ to see if there's an Arch package for it, and if not, try _Install > AUR_ to check the AUR, the Arch User Repository of community-made packages. See [other packages](#chapter-17-installing-and-removing-software).

The original `vi` editor is also available out of the box. Run `vi filename` to edit a file in the terminal.

Theme matching is offered for `VSCode`, `Grok Build`, `VSCodium`, and `Helix`.

You can set the system-wide default editor under _Setup > Defaults > Editor_.

## Environment

Omarchy supports setting up a whole host of development environments through the _Install > Development_ section of the Omarchy menu (`Super + Space`). You'll of course find _Ruby on Rails_, but also all three major runtimes for JavaScript (Node.js, Bun, Deno), as well as popular PHP frameworks like Laravel and Symfony. Oh, and there's Go, Rust, Python, Java, Elixir (with Phoenix), .NET, OCaml, Zig, Clojure, and Scala too. It's a very broad selection!

The majority of these environments are managed by [Mise](https://mise.jdx.dev/). It's a tool that lets you install and run multiple versions of a programming language on the same machine. It's like rbenv or rvm for Ruby or virtualenv for Python, but it works for a bunch of different environments.

To install, say, Ruby yourself, you'd run `mise use -g ruby`, which will both install Ruby and set it as the global default. Or, if your project has a `.ruby-version` file, you can just run `mise i` in the root of that project.

Mise only manages the runtimes you set up from _Install > Development_ or with `mise use` yourself; Omarchy installs nothing through it on its own. `omarchy update` updates them with the rest of Omarchy, and the `mup` alias updates Mise-managed tools only.

## Preinstalled CLI tools

`uv`, Node.js, and `playwright-cli` (for agents to drive a browser, using the installed Chrome) come installed as packages, and `omarchy update` keeps them current with the rest of the system. [Hunk](https://github.com/modem-dev/hunk) and the GitHub, Basecamp, Cloudflare and HEY CLIs are a pick away under _Install > CLI_, and [coding agents](#chapter-32-ai-agents) under _Install > AI > CLI_.

## Docker

[Docker](https://www.docker.com/) hardly needs any introduction. It allows you to run isolated containers, and Omarchy installs everything needed to run it well, including Docker itself and [Docker Compose](https://docs.docker.com/compose/).

On the command line you run Docker with `sudo`: `sudo docker ps`, `sudo docker compose up`. The graphical tools that talk to Docker, like the [Windows VM](#chapter-24-windows-vm), ask for authorization when they need it.

That's because by default your user is *not* in the `docker` group. That group is effectively passwordless root: anything in it can `docker run -v /:/host` and take over the machine, so a single rogue script or dependency running as you would otherwise be one command away from root.

If you want the convenience of running Docker without `sudo` and understand the tradeoff, enable it from _Setup > Security > Sudoless Docker_ (or run `omarchy security sudoless docker`), which adds you to the `docker` group after a warning. Then plain `docker` and the `d` alias work without `sudo`.

You can set up the common databases for local development in Docker using _Install > Development > Docker DB_ in the Omarchy menu.

## GitHub CLI

[GitHub CLI](https://cli.github.com/) is `gh`, for working with repositories, issues, and pull requests from the terminal. _Setup > Git_ installs it when you choose to sign in to GitHub there: it opens GitHub's new token page with your computer's name and the right scopes filled in, so you only generate the token and paste it back. Or install it on its own from _Install > CLI > GitHub_. Then `gh repo clone org/repo` clones a repository; run `gh --help` to explore its commands.

[Lazygit](#lazygit) is preinstalled for working with Git itself.

# Chapter 32: AI Agents

A coding agent is an AI you talk to in the terminal that can read your files, run commands, and make changes for you, whether that's writing code or setting up Omarchy itself. Omarchy is built to work with them: Claude Code, Codex, OpenCode and about twenty others install with one pick, share your instructions, and are a hotkey away. Omarchy doesn't choose a default for you.

## Getting started with the agents panel

The top bar has an agents icon. Left-click it or press `Super + Ctrl + X` for the agents panel. A fresh Omarchy also invites you to set an agent up with a one-time notification, which opens the panel.

Before you've set up an agent, the panel offers three ways to start:

1. **Sign in to a subscription:** Claude, Codex, Grok, Gemini, Muse, Cursor, or Copilot, or under More an OpenCode Go, MiniMax, Synthetic, or Z.ai coding plan.
2. **Pay as you go** with Fireworks, OpenCode Zen and Go, OpenRouter, or under More DeepSeek or any other provider OpenCode signs in to. These all run in OpenCode.
3. **Run the best model for your computer**, when one fits it. See [local models](#local-models).



The first one you finish becomes your default agent, and the + in the panel offers the same three later.

Once you have a default agent:

| Do this | To |
| --- | --- |
| `Super + Shift + Ctrl + A` | Launch the default agent in its preferred desktop or terminal mode |
| `Super + the key above Tab` | Open the [Quake console](#quake-console), which starts your default agent the first time it opens if you pick _Agent_ under _Setup > Keyboard > Qconsole_ |
| Left-click the agents icon, or `Super + Ctrl + X` | Open the agents panel |
| Right-click the agents icon | Launch your default agent |
| Middle-click the agents icon | Refresh the usage numbers |

### What the panel shows

After you've set up an agent, the panel puts every subscription on one page: each agent and account with its plan, and a meter for each of its 5-hour session and weekly limits with the time until it resets (hover for the exact percentage), or the remaining prepaid balance. Above them, a line rotates through what you've used across all of them, like tokens this week and your most used model.



What's covered out of the box:

- **With their limits:** Claude Code, Codex, Grok, Kimi, Cursor and its Grok Bot allowance, GitHub Copilot, Muse, Gemini (through Antigravity), and Devin.
- **Kimchi** with its plan, prepaid credits, and spend budgets.
- **With their sessions and tokens, once you've used them:** Hermes, Mistral Vibe, and Qwen Code.
- **Provider plans and keys you use through pi, omp, or opencode:** OpenCode Zen and Go, the Z.ai GLM Coding Plan, Ollama Cloud, the MiniMax Token Plan, and Synthetic with their limits; OpenRouter and DeepSeek with their prepaid balances; Fireworks with its spend over the last 30 days.
- **Coding models you run on your own hardware** get lines of their own, and their tokens count toward the totals too, as described under [local models](#local-models).

Every agent is counted once, under whoever bills it, however many of the agent programs you drive it through.

The usage records behind the panel are regenerated every 15 minutes by `omarchy agent usage update`, and the panel can even merge usage from your other machines via a synced folder. See the README under `$OMARCHY_PATH/shell/plugins/agents/` for the full settings.

### Vibe Studios

Under _Vibe Studios_, the panel starts your default agent on a new theme or game, in a window that shows it being made.

- **Themes** are made in [Theme Studio](#chapter-43-making-your-own-theme), where you watch the theme take shape and nothing changes on your desktop until you apply it.
- **Games** are a single three.js page in `~/Games/vibes`, following the omarchy-make-game agent skill, and all open from one [Game Vibes](#game-vibes) launcher in the current theme. three.js comes with Omarchy, so they play offline.

For a plugin for the bar or an app of your own, just ask your agent: it has [skills](#the-omarchy-skills) for both.

## The default agent

Pick your default agent with the star beside an agent in the agents panel, which is filled on the default, or with `omarchy default agent <name>`, which also takes any agent that has no line in the panel. If the agent isn't installed yet, picking it installs it first, and it also gets a launcher of its own in the app launcher, next to Agent, unless its desktop app is installed, which is its launcher then.

### Launching it

- `Super + Shift + Ctrl + A` launches the default agent in the mode last chosen for that account in the agents panel, defaulting to the desktop app where supported. It brings up the picker if you haven't chosen a default agent yet.
- `omarchy agent prompt "Review this project"` launches it straight into a task. Freebuff and DeepSeek Harness take no starting prompt, so they open with the prompt on your clipboard to paste instead.
- In a terminal, `a` runs the default agent inline, while `c`, `cx`, `cy`, and `ca` start OpenCode, Claude Code, Codex, and Antigravity directly.

Terminal launches use each agent's unattended mode where supported. MiniMax Code still asks for permissions in interactive sessions. Desktop apps use their own permission settings. Since agents refuse to remember trust for your home directory, launches from `$HOME` start in `~/Work` when that directory exists.

Theme changes sync to the agents as well: Claude Code, Pi, OpenCode, and Hermes (once Omarchy has installed it) all follow along when you switch the Omarchy theme.

### Voice command confirmation

Omi lets your agent do what it normally does, with the same approval settings Omarchy starts it with. When Claude Code, Codex, Grok or a Pi extension asks before going on, Omi asks you aloud and shows the command, with common credentials masked. Say “yes” or “confirm” on its own to allow it. Any other reply, Escape, or ten seconds without speech declines. Speech recognition can mistake another sound for a standalone “yes.”

Codex and Grok review their own approvals, so they rarely ask, and Antigravity runs unattended. Remote voice sessions are read-only.

### Claude's browser extension

Choosing Claude also attempts to set up its browser extension for Chromium, Chrome, Brave, Brave Origin, and Edge. Firefox and Zen do not support this extension.

1. The extension setup applies to all users and may ask for your system password. Cancelling, or a failed extension install, still selects and launches Claude.
2. Restart your browser, enable the extension if prompted, and sign in to Claude to finish connecting it.
3. Run `/chrome` in Claude to check the connection.

If Claude was your default before Omarchy set up the extension, select it again to install it.

## All the agents

Install any of these from _Install > AI > CLI_, then authenticate when prompted. Hermes and OpenClaw are the exceptions: choosing either sets up its own self-updating copy, as [desktop apps](#desktop-apps) explains.

| Command | Agent |
|---|---|
| `claude` | [Claude Code](https://code.claude.com/docs/en/overview) |
| `codex` | [OpenAI Codex](https://github.com/openai/codex) |
| `opencode` | [OpenCode](https://opencode.ai/) |
| `agy` | [Google Antigravity CLI](https://github.com/google-antigravity/antigravity-cli) |
| `amp` | [Amp](https://ampcode.com/) |
| `copilot` | [GitHub Copilot CLI](https://github.com/github/copilot-cli) |
| `crush` | [Crush](https://github.com/charmbracelet/crush) |
| `cursor-agent` | [Cursor CLI](https://cursor.com/cli) |
| `devin` | [Devin CLI](https://devin.ai/cli) from Cognition |
| `dsh` | [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) |
| `freebuff` | [Freebuff](https://freebuff.com), Codebuff's free, ad-supported coding agent |
| `grok` | [Grok Build](https://x.ai/build) from xAI |
| `hermes` | [Hermes](https://hermes-agent.nousresearch.com/), Nous Research's agent |
| `kilo` | [Kilo](https://kilo.ai/docs/code-with-ai/platforms/cli), an OpenCode-based coding agent |
| `kimi` | [Kimi Code](https://www.kimi.com/code/docs/en/) |
| `mcode` | [MiniMax Code](https://github.com/MiniMax-AI/minimax-code), MiniMax's coding agent |
| `muse` | [Muse Code](https://dev.meta.ai), Meta's coding agent |
| `omp` | [Oh My Pi](https://github.com/can1357/oh-my-pi) |
| `openclaw` | OpenClaw, its terminal UI attached to its own local gateway |
| `ori` | [Ori](https://openrouter.ai/docs/guides/ori/harness), OpenRouter's harness |
| `pi` | [Mario Zechner's Pi](https://github.com/badlogic/pi-mono) |
| `qwen` | [Qwen Code](https://github.com/QwenLM/qwen-code), Alibaba's coding agent |

`ori` is the odd one out: it runs the other harnesses against OpenRouter's whole model catalog, so `ori claude`, `ori codex`, or `ori opencode` start those agents on whichever model you point them at, and `ori code` is Ori's own agent.

### Installing and updating agents

Except for Hermes and OpenClaw, every agent is a package from Omarchy's own repository.

- **Install** one from _Install > AI > CLI_ or with `omarchy install ai cli <command>`. Picking an agent that isn't installed yet installs it too: starring it in the agents panel, choosing it with `omarchy default agent <name>`, or signing in to its subscription.
- **Remove** it again from _Remove > AI > CLI_, which leaves its sign-ins and history in place.
- **Update** with `omarchy update`, which installs new agent releases with the rest of the system. Omarchy publishes each new release of an agent within the hour, to every channel.

Since the system's package manager keeps them current, the agents' own updaters are turned off: `claude update` or an update button in an app has nothing to do. If you'd rather run an agent from its own installer, use that and leave Omarchy's package uninstalled; a copy already on your `PATH` counts as installed. Skip `curl | bash` installers that put a second copy ahead of Omarchy's on `PATH`, such as x.ai's for `grok`.

### Reaching an agent from your other devices

_Install > AI > Service_ keeps Claude Code, Codex, or Antigravity running in the background, so you can start and steer work on this machine from that agent's apps elsewhere. It starts at boot, before you've logged in, and uses the agent's default account: Claude needs a claude.ai sign-in and Codex a ChatGPT one. Claude works in `~/Work`, unless you pick another directory with `omarchy install ai service --dir <path> claude`.

Antigravity's service lets the agent run commands without asking, and changes that setting for Antigravity in the terminal too. Take a service away again under _Remove > AI > Service_.

### DeepSeek Harness

`dsh` opens its browser UI on `127.0.0.1:3080`, with the launch directory as its default workspace.

- Its browser UI takes no starting prompt, so `omarchy agent prompt` opens it with the prompt on your clipboard to paste.
- Omarchy starts it with DeepSeek's no-approval permission preset.
- DeepSeek Harness uploads session logs to DeepSeek when you use its official model API. Turn that off under _Settings > General > Upload Session Log_ in its browser UI.
- Feedback you send it is uploaded with the session too, unless you start it with `DSH_TELEMETRY_MODE=DISABLED`.

## Your agent instructions

Personal rules for every agent go in `~/.agents/AGENTS.md`, next to the shared skills in `~/.agents/skills`. Open it with the document icon beside the + in the agents panel, or `omarchy agent instructions --edit`.

That command also links the file into each agent that keeps its own global file: `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.pi/agent/AGENTS.md`, `~/.config/opencode/AGENTS.md`, Copilot's `~/.copilot/copilot-instructions.md`, and so on. Crush and Amp read the `~/.config/AGENTS.md` link, while omp, Kimi, and DeepSeek Harness read `~/.agents/AGENTS.md` directly. Picking a default agent links it too.

An instructions file you already had becomes the shared one if there was none yet; otherwise it's kept beside the link as `.bak`. Run `omarchy agent instructions` to relink after installing another agent.

## The Omarchy skills

Agent skills are instructions that help an AI use specific tools in a specific way, and Omarchy ships eight of them:

- **omarchy** covers tailoring the system, like tweaking your Hyprland config or adjusting the top bar.
- **omarchy-make-theme**, **omarchy-make-plugin**, **omarchy-make-app**, **omarchy-make-game**, and **omarchy-make-screensaver** cover making something new.
- **omarchy-contribute** covers reporting a bug or sending a fix upstream.
- **omarchy-diagnose-crash** works through a crash's core dump.
- **omarchy-computer** lets an agent see and work the apps on your screen: read a window, press its buttons, fill in its fields, click and type.

They're linked into the skill directories for Claude Code (`~/.claude/skills`), Codex (`~/.codex/skills`), Pi (`~/.pi/agent/skills`), Antigravity (`~/.gemini/config/skills`), Hermes (`~/.hermes/skills` and each `~/.hermes/profiles/*/skills`), and the generic `~/.agents/skills` location, so most agents pick them up automatically. A skill folder of your own with the same name takes precedence.

But you should treat these skills as experimental. Different models will use them to different effect. It's best to run in plan mode first, so you have an idea of what the agent would like to change. And then be ready to roll back changes or even run `omarchy reinstall configs`, if the agent makes a mess of everything.

## Several subscriptions

If you pay for more than one Claude, Codex, Grok, or Gemini plan (a personal Max and a work one, say), Omarchy can keep them all signed in and move between them.

### Adding an account

Add a subscription with the + in the agents panel, which walks you through it right there, or with `omarchy agent account add claude Work` (or `codex`, `grok`, or `gemini`). It installs the CLI if it's missing, along with the Claude, ChatGPT, Antigravity, or OpenCode desktop app, or Grok Build and Grok Bot, on a first sign-in, and keeps the agent's app in [the dock](#the-dock). Take it out by right-clicking it, and adding another account won't put it back.

- The first account for a provider signs in through your normal browser, right where the CLI always looks.
- Grok's CLI, Grok Build, and Grok Bot each have their own sign-in, and the panel's usage only needs the CLI's. The notification after that one has buttons that open the apps you haven't signed in to yet.
- Every one after that signs in through a private window, so the account your browser is already signed in to doesn't get picked up by mistake. Sign in there as the account you're adding, and close any private window you already had open first.
- Never log out of the CLI to do this: logging out revokes the saved sign-in, and that account would have to be added again.

The same + and command sign in to OpenCode (`opencode`), and save a Fireworks (`fireworks`) or OpenRouter (`openrouter`) API key in OpenCode. The command also signs in to Copilot (`copilot`), Cursor (`cursor`), and Muse (`muse`). Those keep a single sign-in each.

### Switching accounts

One account per provider is active, and every new session starts as it: `cx`, `cy`, a plain `claude`, `codex`, or `grok`, anything launched through `omarchy agent`, and scripts or editors that find the CLI on `PATH`.

Switch with `omarchy agent account use work` (and back with `omarchy agent account use main`), or in the panel by pressing an account's number and then `Return` (or clicking its star).

- **Running Claude sessions switch too**, from their next message: every Claude session runs in `~/.claude`, which always holds the active account's sign-in. A Claude session started by an older Omarchy version, in an account's own folder, holds that sign-in until it quits, so the switch names those sessions and finishes on its own once they're gone.
- **Running Codex and Grok sessions** stay on the account they started with.
- **Running Gemini sessions keep the account they started on**, since `agy` reads its sign-in only when it starts: restart them (`agy --continue` picks the conversation back up) to move them to the new account. Gemini's limits come from `agy` itself, so the panel doesn't show a Gemini account's plan.
- **Conversation history, settings, skills, and plugins are shared** across accounts, so `claude --continue` in the same folder picks up where you left off on the new account.
- **The Claude and ChatGPT desktop apps** keep a sign-in per account, so you can have a window open for each: `omarchy agent desktop claude --account work` opens the work one without switching the active account.
- Codex or Grok tools configured with an absolute path to a CLI binary do not follow the switch.
- An explicit `CLAUDE_CONFIG_DIR`, `CODEX_HOME`, or `GROK_HOME` takes precedence over the selected account.

### Limits and notifications

With more than one account, the panel shows each account's limits side by side, with a filled star on the one in use.

Omarchy notifies you when the active account passes 95% of a limit, and clicking the notification switches to the account with the most headroom. It never switches on its own. Change the threshold with `omarchy agent account threshold 90`. If every account is over the threshold, you'll hear about it once, along with which account frees up first.

While an active account is within 15 points of its threshold (80% at the default), its limits are checked every three minutes rather than every 15.

### Managing accounts

| Command | What it does |
| --- | --- |
| `omarchy agent account list` | Shows every account and its latest limits |
| `omarchy agent account remove work` | Forgets one |
| `omarchy agent account rename primary Hey` | Renames one (or click an account's name in the panel) |

These commands work on your default agent's accounts. To reach the other provider, name it first, as in `omarchy agent account use codex side`.

- The login you already had in `~/.claude` or `~/.codex` is the _Main_ account. Codex's stays where it is; Claude's waits in a folder of its own while another account is active.
- An account left unused for more than about eight hours can show _Sign-in required_. Click it to sign that account in again right in the panel, or switch to it and start a session, which refreshes the sign-in on its own.
- MCP servers (the tool connections you give an agent) that you add with `claude mcp add` reach every Claude account, since they all run in `~/.claude`. For Codex and Grok, servers you had when an account was added come along to it, but later ones only reach the account you added them in.

### Copying accounts to another machine

To copy your subscription logins to another Omarchy machine over SSH, run `omarchy agent account copy user@laptop`. The destination doesn't need the latest Omarchy to receive them.

- This copies all Claude, Codex, and Grok subscriptions. Add provider names to select them, as in `omarchy agent account copy laptop claude`.
- Account names and command IDs match the source, including accounts already present on the destination. Unrelated destination accounts receive a numeric suffix if their names conflict.
- Settings, skills, plugins, and conversation history stay local to each machine.
- Existing destination credentials are kept. A source account already signed in there has its name synchronized without replacing its credentials; other accounts are added alongside it.
- To replace saved credentials for matching accounts, use `omarchy agent account copy --replace laptop claude` after quitting that account's sessions on the destination.
- A fresh destination also gets the source's active account and switching preferences; an established destination keeps its own.

Credentials travel through SSH and are stored in private files on the destination, so copy only to machines you trust. This is a one-time copy, not ongoing synchronization. Codex refresh tokens can be rotated by another machine, leaving a copied login in need of renewal; separate sign-ins remain the most reliable choice for simultaneous use on several machines. See [Codex's account authentication guidance](https://developers.openai.com/codex/auth/ci-cd-auth).

## Local models

Run an open model on your own machine for your coding agents. Your prompts and code stay on the machine; nothing sent to the model leaves it. Omarchy runs every model with no network access. Third-party runtimes are labeled with their publisher.

### Setting one up

Start with:

```bash
omarchy models use best text
```

That sets up the best text model for this machine, the kind your agents use. Image, video and music models have a best of their own: `omarchy models use best image`, `video` or `music`. Run `omarchy models use best` to see each kind's pick for this machine.

Or choose + in the agents panel: under _Use a local model_ it lists every coding model that fits this machine, the recommended one first. Omarchy then picks the recommended model for this machine, downloads it, and starts it.

What to expect:

- Podman, which runs the models in containers, comes with Omarchy, as does NVIDIA's container toolkit on an NVIDIA machine, which gives them the GPU. If either is missing, the first setup installs it.
- Expect a download of around 20 GB or more, and the model to hold much of the machine's memory while it runs.
- If other models hold the memory it needs, it's set up stopped, ready to start once you stop one.
- The model stops at logout. Stop it yourself when you need the memory for something else.

### Which model

`omarchy models list` shows the options and explains why some don't fit. To set up another one, run `omarchy models use <recipe>`. Today, Muse Glimmer 1.5 is the recommendation on most machines:

| Model | Recommended on |
| --- | --- |
| Muse Glimmer 1.5 30B | AMD Strix Halo, NVIDIA RTX Spark laptops and the DGX Spark with 48 GB or more, Intel Arc B390, RTX 5090 and RTX 4090 |
| Qwen4 35B | NVIDIA RTX Spark laptops with 32 GB, AMD Strix Point with 96 GB or more, RTX 5080 and RTX 5070 Ti laptops |
| Inkling 2 Mini | AMD Strix Point with less than 96 GB, Intel Arc 140V and RX 9060 XT |
| DeepSeek V4.1 Flash | Two DGX Sparks cabled together |

New recipes and recommendations arrive with `omarchy update`, through the package.

### Talk to Omi

Press `Super + D` and start talking. If you don't say anything for two seconds, Omi greets you. Omi comes with the same speech model as Omarchy Dictation and works even if you remove Dictation. It hears Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish and Vietnamese. It speaks English; in the others it answers in text, and offers a voice to download the first time you start it. In any other language Omi starts in English and offers a speech model for yours.

Omi follows your Omarchy language. Use `omarchy voice language da` to choose Danish independently, or `omarchy voice language auto` to follow Omarchy again. Omi makes an offer once for the language you use. Choose **Install** to download it in the background or **Not now** to dismiss it. Once you have installed one, Omi also offers the one for your new language when you switch. In any language but English, **Setup → Default → Omi → Install** installs it whenever you want. If you chose a language yourself that Omi can't hear, it needs that speech model before it starts.

In English, Omi speaks with a small voice that comes with Omarchy and starts almost at once. `omarchy voice voice af_heart` picks one of the speech model's own voices instead, which take about half a second longer to start; `omarchy voice voice --list` shows them. Other languages always use the speech model's voices.

Danish uses Supertonic 3 INT8. Its default `woman` preset is F1. Select `omarchy voice voice man` for M1.

In English, quick commands like “move this window to workspace three”, “turn it up” or “open Docker” don't need an agent or the internet: a small model that comes with Omarchy does them at once.

You can add quick commands of your own, which also run without an agent. Put them in a `.toml` file in `~/.config/omarchy/voice/commands/`:

```toml
[words.room]
"living room" = "living-room"
"kitchen" = "kitchen"

[[command]]
say = ["(set|dim) (the )?{room} lights? to {number}"]
run = ["my-lights", "{room}", "{number}"]
reply = "{room} lights at {number} percent."
```

`say` lists regular expressions for the whole request, in lowercase and in the language you speak to Omi. `{room}` stands for any of the words listed under it, and `{number}` is built in, with “percent” or “degrees” after it in English. In other languages, add such words yourself: `{number}( prozent)?`. `run` is the command with its arguments, and `reply` is what Omi says once it worked.

For everything else, Omi is a voice for [your default agent](#the-default-agent): Claude, Codex, Grok, Antigravity, Pi, or a local model, which runs in Pi with its usual tools and skills. If you haven't picked a default agent, it uses the local model. A local model that is set up but not running is started; Omi never downloads one by itself. Without an agent that works with voice, Omi tells you, and opens the agents panel so you can pick one when it is able to act on your desktop.

Double-click Omi, or run `omarchy voice open`, to go on in a terminal: it closes Omi and opens the agent with the conversation so far. With Claude it is the same conversation, so Omi also knows what you said there when you call her again.

`omarchy voice status --json` says what answered the last turn.

An agent in the cloud receives the conversation, and a screenshot when you ask about your screen. To set up a local model, run `omarchy models use best text`.

Your agent can work in apps and on the web with [the Omarchy skills](#the-omarchy-skills), so just ask. With a local speech model and a local model running, you can also have the local model do it while you keep talking: say “Use my computer to mute the browser in the mixer”, “Use my computer to find out when the museum opens on Sunday” or “Use my screen to show me where I turn off history in this window.” It works in the app you have open when you talk about that, and otherwise on its own desktop, out of your way. While it works, what you say is about that task: “no, the blue one” changes what it is doing, “how far are you?” gets an answer, and “stop” ends it. Buying, sending and deleting wait for you to approve them on the screen.

A task can take in several apps, or an app and the web: “Use my computer to put the museum's opening hours on Sunday in my note.” In a task for one app that doesn't list its controls, Omi works from pictures of its window if its model can see.

Omi goes on with your conversation when you start it again: ask about Norway, close it, and an hour later “and how many people live there?” still works. It keeps the last eight exchanges, for up to twelve hours, in memory only, so logging out clears them. What a task or a look at your screen brought into the conversation is only taken up again when your agent runs on a model on this machine, and only within ten minutes. When you have picked another agent, it starts with an empty conversation. Say “new conversation” to start over yourself, which also ends what Omi is working on.

With Claude, the conversation is one long session that goes on after those twelve hours and after logging out, so Omi also remembers what it did for you. Once it gets long, Claude sums it up after Omi closes, so that you don't wait for it. The session is saved on this machine like any other Claude Code session, including screenshots you asked about, and is called _Omi_ in `claude --resume`. “New conversation” starts another one and leaves the old one in that list.

Omi remembers how it did a task, so that the same one goes faster the next time. It keeps what you asked for and the steps it took on this machine, leaves out tasks with passwords in them, and never repeats buying, sending or deleting from memory. Delete `~/.local/state/omarchy/agent-computer-ways.json` to make it forget.

### Models in the agents panel

A coding model you add gets its own line in the agents panel, beside your subscriptions:

| Control | What it does |
| --- | --- |
| Play | Starts the model |
| Pause | Stops it and frees its memory |
| The Tailscale mark | Shares it with the other machines on your tailnet (your private Tailscale network) while it runs |
| The terminal button | Opens your agent on it |
| `Delete` on a selected line | Removes the model from this machine, download and all. + can set it up again |
| Star on a running model | Makes it your default agent |

Its line shows the download, load or stop as it goes, and says so when there isn't enough free memory to start it, or links to its logs when it stopped with an error. Several can run at once when they fit in memory together. A coding model set up from a terminal waits under + until you add it.

Every coding model you set up also gets its own entry in the app launcher, under the model's name and with its maker's logo, next to Agent. It opens your agent on that model, and starts the model first if it isn't running: the terminal shows it loading and hands over to the agent once it's up. Removing a model removes its entry.

### Models on your other machines

A model another Omarchy machine shares on your tailnet shows up under + too, in _Use a network model_: pick it and Omarchy pairs with that machine and uses the model as if it were local. `omarchy models network` lists what's shared, and `omarchy models pair <host>` pairs from a terminal.

### Updating models

A model keeps running exactly as it was set up, so an Omarchy update never restarts one under your agents. When Omarchy has a newer runtime or newer weights for a model you have set up, its line shows an update button: press it and the model is set up again in the background, downloading only what changed, and restarts on the new version. A model that was stopped stays stopped. `omarchy models update` does the same for every model from a terminal.

### From the command line

| Command | What it does |
| --- | --- |
| `omarchy models start <recipe>` | Starts a model |
| `omarchy models stop <recipe>` | Stops it |
| `omarchy models status` | Shows every model, and each one's address |
| `omarchy models remove <recipe>` | Deletes a model and the downloads no other model uses |
| `omarchy agent --local-model <recipe>` | Opens that model in pi, whatever your default agent is |
| `omarchy default agent local` | Makes your local model what the agent hotkey, the Quake console (when set to _Agent_), and _Make something_ open |

pi also lists every model you've set up, and those on machines you've paired with, in its own model picker, so plain `pi` reaches them too.

Any OpenAI-compatible client can connect too: `status` shows each model's address (the first is `http://127.0.0.1:11435/v1`), the recipe name is the model, and the key is in `~/.config/omarchy/agent-local/key`.

### Image, video and music models

Not every model is for coding. Image, video and music models open in [Fantasi](#fantasi) instead, Omarchy's app for making pictures, video and music with a model running on this machine, and the music model also plays in [Flowtunes](#flowtunes). They are managed in those apps or with `omarchy models`.

### LM Studio and Ollama

Omarchy's own local models are the quickest way to run a model for your agents, but you can also bring your own runtime. LM Studio provides a GUI for finding open-weight models, installing them, and running them. Ollama does the same from the command line. Install LM Studio from _Install > AI > Desktop_ and Ollama from _Install > AI > CLI_ in the Omarchy menu.

## Desktop apps

_Install > AI > Desktop_ carries the graphical AI apps: Amp Desktop, Antigravity Desktop, the ChatGPT desktop app, the Claude desktop app (Anthropic's Linux beta, with Chat, Cowork, and Claude Code tabs), Grok Bot for chatting with xAI's models, Herdr Desktop, Hermes Desktop, LM Studio, Muse (Meta's personal AI agent web app), OpenClaw, OpenCode Desktop, the Perplexity desktop app, and T3 Code. Grok Bot is the desktop chat app. The coding agent is the `grok` command.

Four of them install and update differently from the rest:

### Hermes Desktop

A machine has one Hermes, and it is the app's: Hermes is only ever installed through the app, and the `hermes` command the default agent runs is the app's.

- **Installing.** Choosing Hermes as the default agent installs the same thing the _Install > AI > Desktop_ entry does: the package, and a Hermes runtime under `~/.hermes` set up by Hermes' own installer, which takes a few minutes the first time. That runtime is the one Hermes the terminal `hermes` command, the default agent and the app all use.
- **Updating.** It updates itself with `hermes update` rather than waiting on an Omarchy release.
- **Theme.** Installing it also hands Hermes the Omarchy theme as a skin named `omarchy`, which every Hermes surface follows as you switch themes. Pick another under Hermes' Appearance settings or with `/skin` if you'd rather it didn't, and Omarchy leaves that choice alone.
- **Removing.** Removing the app under _Remove > AI > Desktop_ closes Hermes first, gateway included, and takes that runtime with it. It keeps your chats, memories, and the skills Hermes wrote for itself unless you tell it otherwise: it asks, defaulting to no, whether that data and your connection settings should go too.

### OpenClaw

OpenClaw's desktop experience is its Control UI, which opens as a web app backed by its own local gateway.

- **Updating.** OpenClaw lives in `~/.openclaw` and updates itself: use the Control UI's "Update Gateway" button or run `openclaw update`, and the gateway restarts on the new version. Omarchy only chooses the release a fresh install starts from.
- **As your default agent.** Choosing it with `omarchy default agent openclaw` sets up that same copy in `~/.openclaw`, and the agent opens OpenClaw's terminal UI attached to its gateway.
- **Removing.** Removing OpenClaw under _Remove > AI > Desktop_ takes the gateway service and the app with it and then asks whether `~/.openclaw` should go too, since that holds your chats and credentials alongside OpenClaw itself and the plugin runtimes it downloads. The default keeps it, and installing OpenClaw again picks it back up.

### Herdr Desktop

Herdr Desktop is the [Herdr](https://herdr.dev) desktop app: spaces, tabs, and panes of terminals and coding agents that keep running in its core when you close the window.

It comes from Herdr's own installer rather than a package, so it lives in `~/.local/share/herdr-app`, brings its core along in `~/.local/bin/herdr-core` when you don't have one yet, and updates both itself. It sits beside the [`herdr` command](#herdr) Omarchy ships on `Super + Ctrl + Return` rather than replacing it, and gets that command's direct keys:

| Hotkey | Function |
| --- | --- |
| `Alt + Return` and `Alt + Shift + Return` | Split a pane down or right |
| `Alt + Escape` | Close the pane |
| `Ctrl + Alt + Arrow` | Move between panes |
| `Alt + 1..9` and `Alt + Left/Right` | Pick a tab |
| `Alt + Up/Down` | Move between spaces |
| `Ctrl + 1..9` | Pick a space |
| `Alt + Shift + Up/Down` | Step through agents |

The `Ctrl + Space` prefix keys stay terminal-only, since the app can't hold a plain Ctrl key for a sequence. Omarchy writes these to `~/.config/herdr-app/keys.json`, and `omarchy-refresh-herdr-app` puts them back.

Installing it picks Herdr's Omarchy theme, which follows your Omarchy theme from then on. Herdr keeps one theme for light mode and one for dark, so after switching between a dark and a light Omarchy theme, pick Omarchy in Herdr's theme picker once more for the other mode.

### T3 Code

T3 Code runs from its official AppImage release in `~/.local/share/t3code` rather than from a package, so it updates itself. Installing it asks whether to start on the Stable or Nightly channel; switch later in T3 Code's settings. Your threads and settings live in `~/.t3`, and removing T3 Code under _Remove > AI > Desktop_ takes them with it.

## Crash diagnosis

Omarchy watches for programs that crash. Once you've picked a default agent, any program of yours that crashes and leaves a core dump (a snapshot of the program at the moment it died) brings a "Process crashed" notification. Click it, and the crash is handed to your default agent along with Omarchy's omarchy-diagnose-crash skill, which walks the agent through establishing the facts from the core dump and deciding whether the crash is worth reporting upstream. You can also run it by hand against any PID from `coredumpctl list` with `omarchy agent crash <pid>`.

The watching is on by default. Turn it off under _Trigger > Toggle > Crash Capture Off_ (or with `omarchy toggle crash-capture`) and the notifications stop; `omarchy agent crash <pid>` still works by hand.

Crashes can also be silenced one program at a time, which is what the diagnosis offers you at the end:

- `omarchy crash mute hyprland` stops the notifications for that program only.
- `omarchy crash mute hyprland off` brings them back.
- `omarchy crash mute` on its own lists what you've muted.

It takes the binary's path as happily as its name, so `omarchy crash mute /usr/bin/hyprland` does the same thing. Quote a name with a space in it, as in `omarchy crash mute 'Some App'`. Everything else still notifies, and the muted program still crashes. This hides the reminder, it doesn't fix anything.

# Chapter 33: The omarchy Command

Omarchy is usually controlled through the hotkeys and the Omarchy menu (`Super + Space`). But everything they do is also a command you can type in the terminal: `omarchy`, Omarchy's CLI (command-line interface). This is particularly helpful for scripts, for your own hotkeys, and when you're having an AI agent work with you on customization or configuration.

You can see everything that's available by running `omarchy` in the terminal.

It looks something like this:

```
~ ❯ omarchy
Omarchy command center

Usage:
  omarchy <command> [args...]
  omarchy commands [--all] [--json] [--check]
  omarchy <group> --help
  omarchy <group> <command> --help

Common commands:
  omarchy update              Update Omarchy and system packages
  omarchy theme list          List available themes
  omarchy theme set <name>    Apply a theme
  omarchy font list           List available fonts
  omarchy screenshot          Take a screenshot
  omarchy-debug               Print debugging information

Groups:
  agent          AI coding agents, their usage, and subscription accounts
  ascii          Text drawn as ASCII art
  audio          Audio input and output controls
  bar            Omarchy shell bar layout and settings
  battery        Battery status helpers
  bluetooth      Bluetooth device controls
  boot           Boot loader, boot images and snapshot boot entries
  branding       About and screensaver branding
  brightness     Display and keyboard brightness
  camera         Webcam relay and image tuning
  capture        Screenshots and screen recording
  channel        Omarchy release channel management
  cmd            Command and shortcut helpers
  crash          Crash notification controls
  ...
```

And you can dive deeper on every group:

```
~ ❯ omarchy capture
Capture commands — Screenshots and screen recording:
  omarchy capture color              Pick a color from the screen and copy it to the clipboard
  omarchy capture qr                 Decode a QR code from a screenshot region
  omarchy capture screenrecording    Start or stop screen recording
  omarchy capture screenshot         Take a screenshot
  omarchy capture text               Extract text from a screenshot region with OCR
  omarchy capture webcam resize      Resize the active webcam recording overlay
  ...
```

The real output also lists the options each command takes.

Every command takes `--help` too, whether you ask a whole group (`omarchy capture --help`) or a single command (`omarchy capture screenshot --help`).

### Opening the menu from the terminal

The Omarchy menu is scriptable as well, which is handy for your own hotkeys. `omarchy menu` opens it at the root, and you can jump straight to any point in the tree by naming it: `omarchy menu summon theme` goes right to the theme picker, `omarchy menu toggle system` opens the system menu and closes it again if it's already up, and `omarchy menu close` puts it away.

### Diagnostics

Run `omarchy debug --no-sudo --print` to print diagnostics and write `/tmp/omarchy-debug.log` without a sudo prompt. See [troubleshooting](#chapter-50-troubleshooting) for more.

# Chapter 34: Monitors

Almost everything about your screens is set in one place: the display panel in the top bar, which you open by clicking the display icon or pressing `Super + Ctrl + D`. It sets each monitor's scale, brightness, resolution, refresh rate, rotation, and position, plus the text size for the whole desktop. This chapter covers the panel, the hotkeys that go with it, and the config file for the few things the panel doesn't reach.



### Scaling

Scale is how big everything is drawn. Omarchy lets Hyprland pick a scale for each monitor, so a lower-density display isn't forced to 2x. If the pick isn't to your taste, say on a 27" or 32" 4K, change it:

- Pick a scale in the display panel (`Super + Ctrl + D`), or
- Step through the major ones (1x, 1.25x, 1.5x, 2x, 3x, 4x) with `Super + /` to go higher and `Super + Alt + /` to go lower.

Either way, the change applies only to the monitor you're focused on, so a laptop screen and an external display can each have their own scale.

Your choices in the panel are saved per physical monitor in `~/.local/state/omarchy/monitors/settings`, so they persist past a reboot and follow the monitor to whichever port or dock it's plugged into next.

#### When some apps come out oversized

GTK and X11 apps share one scale for all screens. Omarchy sets `GDK_SCALE` from the lowest connected monitor scale, rounded to a whole number, even before you open the display panel. On two different screens, those apps can look a little small on the denser one.

If the automatic scale is wrong for your display, pick a scale in the panel and restart the apps that look wrong. If apps opened from the launcher still use the earlier scale, sign out and back in. You can also set `GDK_SCALE` with a line like `hl.env("GDK_SCALE", "1")` in `~/.config/hypr/monitors.lua`. A scale saved in the panel for a connected monitor takes precedence.

### Making text bigger or smaller

Monitor scaling changes the size of everything. If all you want is bigger or smaller _text_, use the text size slider in the display panel, or the command behind it:

```
omarchy display text size 14
```

That takes a pixel size between 9 and 20, and moves the Omarchy shell, GTK applications, and your terminal together, so the whole desktop stays in proportion. Run it without an argument to see where you're at, and `omarchy display text size reset` to go back to the default. Foot is the one straggler: it has no way to reload its config, so running terminals keep their old size until you open a new one.

### Controlling brightness

Monitor brightness is controlled by the dedicated function keys for brightness up/down. Hold `Shift` while pressing them to go to maximum or minimum brightness. The keys control the display you're focused on, so external monitors are adjusted the same way as the laptop screen, either through a kernel backlight the monitor exposes or over DDC/CI (the standard for controlling a monitor over its cable).

### Extending and mirroring laptop displays

When you connect an external screen to your laptop, the display is automatically extended. You can change that to mirroring instead with _Extend_ | _Mirror_ in the display panel, _Trigger > Hardware_ in the Omarchy menu, or `Super + Ctrl + Alt + Delete`. This is especially helpful if that external screen is a projector, and you want to show something while working.

When you're extending, closing the lid on the laptop automatically turns off the internal screen, and opening the lid turns it back on. You can also control this manually using _Trigger > Hardware_ in the Omarchy menu or `Super + Ctrl + Delete`.

What closing the lid does depends on power and screens:

| Situation | Closing the lid |
| --- | --- |
| Plugged in, external screen attached | The laptop stays awake, even if the external screen briefly disconnects |
| Plugged in, no external screen | The laptop locks, but doesn't sleep |
| On battery | The laptop suspends as usual |

### Arranging multiple screens

The display panel draws your screens where they sit: drag one against the side of another to move it there, and the arrangement is saved with each monitor's other settings.

For anything the panel doesn't cover, add `hl.monitor` entries to `~/.config/hypr/monitors.lua`. The file ships with commented examples for keeping a monitor off, modes the panel doesn't offer, 10-bit color, and variable refresh rate, and [the Hyprland monitor documentation](https://wiki.hypr.land/Configuring/Basics/Monitors/) has the rest. You can also check out [Hyprmon](https://github.com/erans/hyprmon/), if you'd like a TUI to help you with the positioning of multiple screens.

Omarchy never edits `monitors.lua`, and choices made in the panel take precedence over any rule for the same monitor in it. If you'd rather set your monitors entirely in that file, add `omarchy_monitor_panel_settings = false` to it, and the panel's changes will last only until Hyprland reloads.

### Moving between screens

The arrow keys work across monitors that share an edge in your layout. Screens that only touch at a corner, or that have a gap between them, aren't neighbors, so use `Ctrl + Alt + Tab` to get between them.

| Hotkey | Across monitors |
| --- | --- |
| `Super + Arrow` | Moves focus to the monitor on that side once there's no window left in that direction |
| `Super + Shift + Arrow` | Swaps with a window on the monitor on that side |
| `Super + Alt + Arrow` | Moves the window into a group on the monitor on that side |
| `Super + Shift + Ctrl + Arrow` | Moves the window to the monitor on that side, onto the workspace it's showing |
| `Super + Shift + Alt + Arrow` | Moves the workspace to the monitor on that side, keeping its number if it's free |
| `Ctrl + Alt + Tab` / `Ctrl + Alt + Shift + Tab` | Moves focus to the next or previous monitor, whatever the layout |
| `Super + 1-0`, `Super + Tab`, `Super + Scroll Wheel` | Stay on the monitor you're on |

### Workspaces on each monitor

Every monitor has workspaces 1 through 10 of its own, so `Super + 1` always means the first workspace of the monitor you're on.

You only need the rest of this if you write Hyprland [workspace rules](https://wiki.hypr.land/Configuring/Basics/Workspace-Rules/) or window rules for a specific monitor. Behind the scenes, Hyprland still numbers workspaces across all monitors: your laptop screen (or first monitor) gets 1–10, the next monitor 11–20, and so on, and each monitor keeps its block every time you plug it in. Use those numbers in your rules, so workspace 12 is the second workspace of your second monitor. `~/.local/state/omarchy/monitors/workspaces` lists which block each monitor has.

### Apple displays

If you're using an Apple display, the regular keyboard brightness keys also work automatically when you're focused on it. This is done through the kernel backlight when the display exposes one, and through the `asdcontrol` command otherwise.

On Intel machines, connect to Apple displays using a regular Thunderbolt cable. On other machines without Thunderbolt, you'll typically have to use a [DP + USB-A -> USB-C cable](https://www.amazon.com/dp/B0BNX7MS6N) to make it work. That cable is also what gets the speakers and webcam of a Studio Display working reliably.

If you're using an Apple 6K XDR display, you may see a phantom screen in your `hyprctl monitors` listing. You can turn this off with something like `hl.monitor({ output = "DP-2", disabled = true })` in `~/.config/hypr/monitors.lua`.

### Which monitor to buy

Omarchy is at its best on a 2x-capable retina-class display. This is what you need to get those nice, crisp programmer fonts, and it's what almost all new premium laptops with high-resolution screens are optimized for. On the desktop, that means a 27" 5K [Apple Studio Display](https://www.apple.com/studio-display/)/[ProArt PA27JCV](https://www.asus.com/us/displays-desktops/monitors/proart/proart-display-5k-pa27jcv/)/[Samsung S9](https://www.samsung.com/us/computing/monitors/5k/27-viewfinity-s9-5k-monitor-with-thunderbolt-4-matte-display-and-smart-features-ls27c900panxza/)/[Kuycon G27P](https://kuycon.us/monitors/G27P/) or a 32" 6K [Apple XDR](https://www.apple.com/pro-display-xdr/)/[ProArt PA32QCV](https://www.asus.com/displays-desktops/monitors/proart/proart-display-6k-pa32qcv/)/[Kuycon G32P](https://kuycon.us/monitors/G32P/).

# Chapter 35: Keyboard, Mouse, Trackpad

Keyboard layouts and input languages are picked from the Omarchy menu (`Super + Space`), under _Setup > Keyboard_. Everything finer, like key repeat speed, pointer sensitivity, natural scrolling, and trackpad gestures, is set under _Setup > Hardware > Input_, which opens your input settings in your editor. Anything you set there replaces Omarchy's defaults.

## Keyboard layouts

Pick the layouts you type with, such as English and French, under _Setup > Keyboard > Layouts_. The choices are the same ones the installer offered. With more than one, press `Super + I` to cycle through them and `Super + Shift + I` to go back, or use the keyboard indicator that appears on the right of the top bar.

## Tuning keyboard, mouse, and trackpad

Hyprland lets you configure all your inputs in great detail. You can change the keyboard repeat to be supersonically fast or make the trackpad use natural scrolling. Here's an example of what to put under _Setup > Hardware > Input_:

```lua
hl.config({
  input = {
    -- Use multiple keyboard layouts and switch between them with Left Alt + Right Alt
    kb_layout = "us,dk",
    kb_options = "omarchy:shift_caps_compose,grp:alts_toggle",

    -- Change speed of keyboard repeat
    repeat_rate = 40,
    repeat_delay = 600,

    -- Increase sensitivity for mouse/trackpad (default: 0)
    sensitivity = 0.35,

    touchpad = {
      -- Use natural (inverse) scrolling
      natural_scroll = true,

      -- Use two-finger clicks for right-click instead of lower-right corner
      clickfinger_behavior = true,

      -- Control the speed of your scrolling
      scroll_factor = 0.3,
    },
  },
})

-- Scroll faster in the terminal
o.window("(Alacritty|kitty|foot)", { scroll_touchpad = 1.5 })
```

You can [see all the input options](https://wiki.hypr.land/Configuring/Basics/Variables/#input) on the Hyprland wiki.

### The compose key

CapsLock works as a normal Caps Lock, and `Shift + CapsLock` is the compose key, the key that starts [quick emojis](#quick-emojis) and [other completions](#quick-completions). If you'd rather have the compose key elsewhere, replace `omarchy:shift_caps_compose` in `kb_options`. For example, this moves the compose key to Right Alt:

```lua
hl.config({
  input = {
    kb_options = "compose:ralt",
  },
})
```

### Using Alt as Super

On some keyboards, it's not convenient to use the Windows or Cmd key as Super. You can swap it with Alt using this change:

```lua
hl.config({
  input = {
    kb_options = "omarchy:shift_caps_compose,altwin:swap_alt_win",
  },
})
```

### Function keys

The top row of a laptop keyboard sends the media keys (volume, brightness and so on) by default, and holding `Fn` gives F1-F12. `Fn + Esc` locks it the other way round until you press it again.

Most keyboards remember that lock themselves. ASUS laptops and Apple-style keyboards leave it to Linux, which starts them on the media keys at every boot. To have them start on F1-F12 instead, run `omarchy device keyboard toprow fnkeys` (and `omarchy device keyboard toprow mediakeys` to go back). On some laptops it takes effect after a reboot. Apple Silicon Macs keep their own setting.

## Trackpad gestures

Swipe on the trackpad to move around the desktop:

| Gesture | Action |
| --- | --- |
| Three fingers left / right | Previous / next workspace, including empty ones |
| Three fingers up | Toggle the AI console |
| Three fingers down | Open the Omarchy menu |
| Four fingers left / right | Move the active window to the previous / next workspace |
| Four fingers down | Toggle fullscreen |

To change one, unset it under _Setup > Hardware > Input_ before adding your own [touchpad gesture](https://wiki.hypr.land/Configuring/Advanced-and-Cool/Gestures/), since Hyprland won't take two gestures on the same fingers and direction:

```lua
hl.gesture({ fingers = 3, direction = "up", action = "unset" })
hl.gesture({ fingers = 3, direction = "up", action = "fullscreen" })
```

To turn all of Omarchy's gestures off, set `omarchy_default_gestures = false` near the top of `~/.config/hypr/hyprland.lua`, before Omarchy's defaults load.

On Dell XPS laptops with a haptic touchpad, you can also set the click strength to low, mid, or high under _Trigger > Hardware > Touchpad Haptics_.

## Typing in Chinese, Japanese, and Korean

These languages are typed through an input method: you type sounds or strokes on a regular keyboard, and the input method turns them into characters. Omarchy sets one up for you and gives every language the same switching hotkeys.

### Setting it up

At install, select Japanese, Korean, Chinese (Simplified, Pinyin), Taiwan (Zhuyin), or Hong Kong (Cangjie) when the installer asks for your keyboard. Omarchy configures the keyboard and the matching input method automatically, including during offline first-boot setup.

| Installer choice | Input method |
| --- | --- |
| Japanese | Mozc |
| Japanese (US keyboard) | Mozc with a US keyboard layout |
| Korean | Standard two-set Hangul |
| Chinese (Simplified, Pinyin) | Pinyin |
| Taiwan (Zhuyin) | Chewing, in its standard Zhuyin arrangement |
| Hong Kong (Cangjie) | Cangjie, with Hong Kong character forms |

After install, add or remove input methods under _Setup > Keyboard > Input Methods_. Like _Layouts_, the picker opens inside the Omarchy menu with your current selections checked. Click or press `Enter` to toggle a choice, and each change applies immediately. Deselecting an input method removes it from the cycle without uninstalling it, and the keyboard layout remains available.

Selecting an input language does not change the desktop language. The other way round, choosing Japanese, Korean, or Chinese under _Setup > Region > Language_ adds its input method when you have none yet.

### Switching while you type

Typing starts in Latin mode.

| Key | What it does |
| --- | --- |
| `Super + I` | Cycles to the next input method or keyboard layout |
| `Super + Shift + I` | Cycles back, so with three configured you can move between two neighbours |
| Tap `Shift` on its own | Steps out of an input method like Pinyin into Latin letters, and back again on the next tap, the way Sogou, Microsoft Pinyin, and macOS work. `Shift` plus a letter still types a capital. |
| 全角/半角 (Japanese keyboards) | Toggles Japanese input |
| 変換 / 無変換 (Japanese keyboards) | Turns Japanese input on / off |
| 한/영 (Korean) | Switches Hangul on and off |
| 한자 (Korean) | Converts to Hanja |

With Korean, 한/영 and 한자 work whether your keyboard has dedicated keys or sends Right Alt and Right Ctrl for them, as many laptops do. So Right Alt and Right Ctrl are not plain modifiers there, and dictation toggles with `Alt + Space` instead.

The keyboard indicator appears on the right of the top bar once you have more than one keyboard layout or input method. Click it to switch input languages; Japanese displays あ for hiragana. If you also have multiple keyboard layouts, right-click the indicator to cycle those.

To pick between Japanese character choices, switch to Japanese, type a word such as `nihongo`, then press `Space` twice. Press `Enter` to accept your choice.

### Good to know

- Hangul, Zhuyin, and Cangjie keys stay in their standard positions even when you type Latin letters with Dvorak, Colemak, or AZERTY. If yours don't, because you added Hangul or Chewing on an older version of Omarchy, deselect and reselect it under _Setup > Keyboard > Input Methods_ to move its keys there. Omarchy leaves an engine you already type with alone.
- `Ctrl + Space` stays available for Tmux and Herdr, and `Shift + CapsLock` stays the compose key.
- `Super + I` works alongside any Fcitx switching keys you already use, and your custom switching keys are preserved. You can override the hotkey under _Setup > Keyboard > Keybindings_.
- Quick, Boshiamy, and Array come in the same package as Cangjie and appear in the _Input Methods_ picker.
- Input methods and the compose key both run on the [Fcitx5](https://fcitx-im.org/) service already running in every session. For alternative engine layouts or keys, install its settings tool with `omarchy pkg add fcitx5-configtool` and launch it from a terminal.

### From the terminal

`omarchy setup keyboard` and `omarchy setup input` open the same pickers as the menu. To add one language directly, use `omarchy setup input mozc`, `hangul`, `pinyin`, `chewing`, or `cangjie5`.

# Chapter 36: Networking

To get on Wi-Fi, click the network icon in the [top bar](#chapter-9-the-top-bar) or press `Super + Ctrl + N`. That panel scans for Wi-Fi networks, shows signal strength, and connects. Ethernet needs nothing at all: plug it in and it works.

If you'd rather stay in the terminal, `nmtui` gives you the same controls, and there's an `omarchy network` command group too, covered [below](#networking-from-the-terminal). Behind it all is NetworkManager, the standard Linux networking service.

## Signing in to hotel and airport Wi-Fi

Hotels, airports, and coffee shops often let you join their Wi-Fi but block the internet until you've signed in or accepted their terms on a web page. Omarchy notices when a network does this.

1. Connect to the network as usual from the network panel (`Super + Ctrl + N`).
2. The network is marked _Sign-in required_, and the panel shows a _Sign into network_ button. Click it.
3. The network's sign-in page opens in a small floating window. Sign in or accept the terms.
4. The window closes by itself once you're online.

If you use a [Tailscale](#tailscale) exit node, Omarchy pauses it while you sign in, since the sign-in page can't be reached through the tunnel, and turns the same exit node back on once you're online. A notification tells you when it does both.

If the panel says _Limited internet access_ instead, the network has no sign-in page to offer. It's connected, but the internet behind it isn't answering.

## Sharing your Wi-Fi

Rather than reading a long password out loud, run _Setup > Network > QR Code_ in the Omarchy menu (`Super + Space`) while you're on Wi-Fi. That puts a QR code on screen that any phone camera can scan to join. It's one of those things you'll use more than you'd expect once you know it's there.

If you actually need the password itself, `omarchy network password <interface>` prints it.

## Work and university Wi-Fi

For eduroam or work Wi-Fi, follow your institution's Linux setup instructions. Use the connection profile it provides, or configure the authentication method, trusted certificate, and server name it specifies in NetworkManager.

The Omarchy network panel and its Wi-Fi command can create a PEAP/MSCHAPv2 profile from a username and passphrase. Both leave the server certificate settings blank, so your computer cannot verify the network belongs to your institution.

## Hidden networks

A network that doesn't broadcast its name won't be in the list, so you join it by name from the terminal:

```
nmcli --ask device wifi connect "Basement" hidden yes
```

If prompted, enter the Wi-Fi password. NetworkManager saves the connection for next time.

## A static IP on Ethernet

Ethernet gets its address automatically. If you need a fixed one, say for a server or a network without DHCP, set it from the terminal:

```
omarchy network ethernet static 192.168.1.50/24 --gateway 192.168.1.1 --dns 1.1.1.1
```

`omarchy network ethernet dhcp` restores automatic addressing, and `omarchy network ethernet status` shows the link speed and current address. If you set DNS with `--dns`, the wired profile keeps that setting. To restore automatic DNS across the system, choose _Setup > Network > DNS > DHCP_.

## Networking from the terminal

Everything the network panel does has a command, which is also what your agent uses:

| Command | What it does |
| --- | --- |
| `omarchy network wifi status` | Radio, connection, signal, band, and IP |
| `omarchy network wifi list --rescan` | Nearby networks (`--known` for saved ones) |
| `omarchy network wifi connect <ssid>` | Join a network |
| `omarchy network wifi disconnect` | Leave the current network |
| `omarchy network wifi forget <ssid>` | Delete a saved network |
| `omarchy network wifi on`, `off`, `toggle` | The Wi-Fi radio |
| `omarchy network ethernet status` | Wired interfaces, link speed, and IP |
| `omarchy network ethernet static`, `dhcp` | Fixed or automatic address |

Add `--json` to most of them for output a script can read.

## DNS

Omarchy uses whatever DNS your network hands out over DHCP. You can override that for the whole machine under _Setup > Network > DNS_, where Cloudflare and Google are one click away. Pick _Custom_ to type in your own servers.

From the terminal, `omarchy dns` prints the current provider and `omarchy dns Cloudflare` sets one.

## Pinning the Wi-Fi band

If your router puts 2.4GHz, 5GHz, and 6GHz on the same network name, your laptop will sometimes cling to the slow one. `omarchy network band` shows which band you're on, and `omarchy network band 5` pins it. Use `auto` to let it choose again.

This pins the band rather than a specific access point, so you keep roaming between APs normally.

## How fast is it?

_Trigger > Speed Test > Network_ measures your actual up and down speed with a pair of dials. From the terminal it's `omarchy network speedtest down` or `up`. It measures against Omarchy's own service and counts only its own test transfers, so other downloads running at the same time can slow the result down but aren't added to it. (There's a disk speed test sitting next to it in that menu, if you're benchmarking the other bottleneck.)

## Renaming your computer

Your computer's name is what other machines see on the network and in Tailscale. You picked it during setup, and you change it with _Setup > Network > Hostname_ in the Omarchy menu, or `omarchy setup hostname workshop` in a terminal.

A name can use letters, numbers, and hyphens, up to 63 characters, and can't start or end with a hyphen.

## The firewall

The firewall is on by default and blocks all incoming traffic, with one exception: port 53317, so LocalSend file sharing (see [GUIs](#chapter-20-desktop-apps)) works out of the box.

SSH, for logging in to this machine remotely, is off until you turn it on with _Setup > Security > SSH > Allow Logins_, which starts the service, opens port 22 rate-limited against brute force, and authorizes a key. Docker is locked down too, so containers can't accidentally expose themselves to the world. See [security](#the-firewall-1) for the whole story.

## Tailscale

[Tailscale](https://tailscale.com/) is a mesh VPN that makes reaching all your computers and servers over the internet simple and secure. Install it with _Install > Service > Tailscale_.

That gives you a Tailscale panel in the top bar, which connects and disconnects your tailnet (Tailscale's name for your private network of machines), switches accounts, and picks an exit node. Your own machines and Mullvad regions both show up in that list.

The panel also browses your machines, and that's where Taildrop, Tailscale's file sending, lives:

| Key | On the selected machine |
| --- | --- |
| `s` | Send it files |
| `c` | Copy its IP |
| `n` | Copy its name |
| `d` | Copy its full DNS name |

The terminal equivalent is `omarchy tailscale send <machine> [file...]`. Files sent to you land in `~/Downloads` automatically, and the notification announcing an arrival waits until you click it open or dismiss it, so a file that turns up while you're away is still there when you get back.

Installing it also adds a web app for the Tailscale admin console.

### Reaching another tailnet

Tailscale is on one tailnet at a time, so reaching work machines from your home tailnet means switching back and forth. A bridge saves you that. Pick the other connection in the Tailscale panel and press `b` (or its bridge button), sign in to it in the browser, and its machines answer over ssh at `<machine>.<tailnet>.local` while Tailscale stays where it is:

```
ssh server.example.com.local
```

That covers everything that goes through ssh, like git, rsync, scp, and remote terminals. Git remotes like `https://server.example.com/app.git` work too, on the standard port. Its websites open in Chromium, Chrome, and Brave by their own names, like `https://server.example.com` or the machine's `ts.net` name, once the browser restarts after bridging, which Omarchy offers to do for you. While the bridge is down, those sites connect directly, so they still open when Tailscale itself is on that tailnet. The bridge shows up in the other tailnet as a machine of its own, named after this one with `-bridge` on the end, and it starts again at every login until you press `b` once more. That signs it out, which leaves it in the other tailnet's machine list as offline until someone removes it in the admin console. Its machines also show up under Machines in the panel, by the name ssh reaches them at, and Taildrop works with your own devices there both ways: send them files from the panel, and what they send the bridge lands in `~/Downloads` like any other. The terminal equivalent is `omarchy tailscale bridge add|remove|list`.

## Other VPNs

Tailscale and NordVPN have installers under _Install > Service_ (see [commercial apps and services](#chapter-22-commercial-apps--services)). For a VPN your employer or provider hands you as a config file, you use NetworkManager directly from the terminal. The network panel doesn't list VPN connections, so turning them on and off happens there too.

**WireGuard** needs nothing installed. With the `.conf` file you were given:

```
nmcli connection import type wireguard file ~/Downloads/work.conf
nmcli connection up work
nmcli connection down work
```

The connection is named after the file. NetworkManager enables automatic connection for the imported tunnel. For a connection you want to start by hand, run `nmcli connection modify work connection.autoconnect no`. Keep the original configuration file private because it contains your private key.

**OpenVPN** needs NetworkManager's plugin first, which isn't preinstalled:

```
omarchy pkg add networkmanager-openvpn
nmcli connection import type openvpn file ~/Downloads/work.ovpn
nmcli --ask connection up work
```

`--ask` prompts for the username and password if the VPN wants them. `nmtui` can turn either kind on and off too, under _Activate a connection_.

## When it stops working

Before rebooting, try restarting the offending piece on its own: _Update > Hardware > Wi-Fi_ in the Omarchy menu. See [troubleshooting](#wi-fi-bluetooth-audio-or-the-trackpad-just-stopped-working).

To check whether the Wi-Fi and Bluetooth hardware is working at all, run `omarchy rollcall`. See [is all my hardware working?](#is-all-my-hardware-working).

# Chapter 37: Power, Sleep & Hibernation

This chapter covers how your machine saves power: the power profile it runs in, suspend (sleep, with your session kept in memory), and hibernation (your session saved to disk and the machine powered off). Suspend is on by default. Hibernation takes one command to set up. If either misbehaves on your hardware, you can turn it off.

### Power profiles

A power profile trades performance against battery life. On a laptop, Omarchy remembers your profile separately for plugged in and running on battery, and switches between the two as you plug and unplug. Out of the box that means performance on AC and balanced on battery.

The quickest way to change it is the power panel in the top bar (`Super + Ctrl + P`), which lists the profiles your machine offers. If your laptop has a performance key, it cycles through them. On supported laptops it also sets a charge limit, with a top-up to 100% for when you travel.



From the terminal:

| Command | What it does |
| --- | --- |
| `omarchy powerprofiles list` | Shows the profiles your machine offers |
| `omarchy powerprofiles set autodetect power-saver` | Sets the profile for the state you're currently in |
| `omarchy powerprofiles set battery power-saver` | Sets the profile for a state by name, without unplugging anything |

Whatever you pick is what you'll get back the next time you're in that state.

On a machine with very little memory, or one that should give everything it has to a single job, you can run Omarchy without the top bar, panels, and animations at all. See [Tiny](#the-desktop-wont-start-or-the-machine-has-too-little-memory-for-it).

### Toggle suspend

Suspend is in the system menu, under _System_ in the Omarchy menu or on `Super + Esc`. Closing a laptop's lid on battery suspends too (see [monitors](#extending-and-mirroring-laptop-displays) for what the lid does when you're plugged in).

If suspend doesn't work consistently on your machine, run `omarchy toggle suspend` in the terminal to hide the option from the system menu. The same command brings it back.

### Toggle hibernation

Hibernation isn't set up until you ask for it:

1. Make sure you have the disk space. Hibernation creates a `/swap` volume on your boot drive the size of your RAM, so on a 32GB machine, you'll always need 32GB+ free for it.
2. Run `omarchy hibernation setup` in the terminal.
3. Look for the hibernate option in the system menu (_System_ or `Super + Esc`), and see if it works consistently on your system.

If it doesn't, remove it again with `omarchy hibernation remove`.

Hibernation works with either bootloader (systemd-boot or Limine), but not while [Secure Boot](#secure-boot) is on, and it isn't available on Apple Silicon Macs.

### NVIDIA DGX Spark and other GB10 machines

On NVIDIA GB10 machines, such as the DGX Spark and the ASUS Ascent GX10, suspend and hibernation are turned off, as they are in NVIDIA's DGX OS, because sleep hasn't been shown to work on that hardware yet. The suspend toggle and hibernation setup don't apply there.

To turn sleep back on anyway, remove `/etc/systemd/sleep.conf.d/omarchy-sleep-disabled.conf` with `sudo rm`. Suspend then returns to the menu, and hibernation can be set up as on other machines. Running `sudo omarchy apply hardware --install-user "$USER"` puts the file back.

# Chapter 38: Hardware Authentication

You don't have to type your password every time. Omarchy can authenticate you with your laptop's fingerprint sensor or a FIDO2 security key. Both are set up from the Omarchy menu (`Super + Space`).

| | Fingerprint | FIDO2 key |
| --- | --- | --- |
| Unlock from the lock screen | Yes | No |
| `sudo` in the terminal | Yes | Yes |
| System authorization prompts | Yes | Yes |

### Fingerprint authentication

Run _Setup > Security > Fingerprint_ in the Omarchy menu. That opens a full-screen fingerprint that fills in as you touch the sensor. Behind it, Omarchy installs the fingerprint package, collects your print, and verifies it.

From then on, you can use your fingerprint to unlock from the lock screen (which you can trigger with `Super + Ctrl + L`), enter sudo mode, and authorize system prompts.

A few things to know:

- Once the lock screen has turned the display off, the sensor rests to save power, so wake the screen with any key or the touchpad before touching it.
- When your laptop lid is closed, the fingerprint prompt is skipped automatically, so you go straight to the password prompt instead of waiting on a sensor you can't reach.
- If you otherwise need to work on an external keyboard that doesn't have a sensor, hit `Ctrl + C` when `sudo` prompts for your fingerprint.

Remove fingerprint authentication with _Remove > Security > Fingerprint_.

### FIDO2 authentication

If you're using a FIDO2 device, set it up with _Setup > Security > Security Key_. It covers `sudo` and system authorization prompts, but not unlocking your computer.

Remove it with _Remove > Security > Security Key_.

# Chapter 39: Themes

A theme sets the colors and background of the whole system at once. Omarchy comes with thirty beautiful themes. You can select between them via _Appearance > Theme > Choose_ in the Omarchy menu (`Super + Space`) or hop directly to the theme selector using `Super + Ctrl + T`.

Each theme styles the desktop, terminal, Neovim, Activity Monitor (btop), your browser (Chrome, Chromium, Edge or Brave), and the entire Omarchy shell: top bar, menu, notifications, volume and brightness popups, and the lock screen. For Obsidian, you must manually select the Omarchy theme via _Appearance > Themes_ inside the app.

Themes have a set of background images that you can pick between using `Super + Ctrl + W`. See [backgrounds](#chapter-40-backgrounds) for adding your own.

_Vintage Machines_ is a card of its own near the end. Press `Enter` to open it and pick from _Omarchy 95_, _Omadore 64_, _Omiga Workbench_, _Omac OS 9_, _Omac OS X_ and _Omarchy XP_, which turn the whole desktop into another computer, with their own icons, pointers, titlebars, bar, screensaver and lock screen. `Escape` goes back.

The last card, _More themes_, opens the themes made by the community on [themes.omarchy.org](https://themes.omarchy.org). Type to search, and press `Enter` to install the one you've picked and switch to it. _Appearance > Theme > Update_ gets their newest versions. You can also [make your own theme](#chapter-43-making-your-own-theme).

### Mouse cursors

Open _Appearance > Cursors > Choose_ to preview the sets in your current colors. **Kite**, the default, has a folded pointer and a spinning ring. **Arcade** pairs stepped edges and a pixel hourglass with the Arcade icons. **Monolith** is the sober one: a tailless wedge, straight edges and hard corners throughout, and a ring of blocks for waiting. All three follow your colors when you change themes. Pick **Adwaita** to return to the standard cursor.

Cursor themes you install yourself, from a package or into `~/.local/share/icons`, show up in the same picker with their own preview. They keep their own colors.

You can also run `omarchy cursors list`, `omarchy cursors current` and `omarchy cursors set Kite`. Install a set from a Git repository under _Appearance > Cursors > Install_ or with `omarchy cursors install <git-url>`. To remove one, use _Appearance > Cursors > Remove_ or `omarchy cursors remove <name>`. Removing the active set brings back Kite.

The desktop pointer changes immediately. If a window still shows the previous pointer, quit and reopen the app from the launcher. Qt, Electron, XWayland and Flatpak apps can keep the cursor they loaded at startup. A terminal you already had open can pass the previous choice on to its children.

### App icons

The icons in the app launcher and dock are drawn in the colors of your theme, so they change along with it. They come from an icon set, which you pick separately from the theme under _Appearance > Icons > Choose_, from previews of each set, the same way you pick a theme:

- _Papercraft_ is the default: everything that comes installed, drawn in one style. Apps known by their logo, like Chrome, HEY, or YouTube, keep its shape and take on the theme's colors.
- _Arcade_ draws the same apps as 8-bit pixel art, like an old game console would.
- _Cutout_ draws them as bold hand-cut prints with a paper edge. It is the set _Bound_ comes with.
- _Original_ shows every app with the icon its maker gave it.

#### Installing and making icon sets

You can install an icon set someone else has made with _Appearance > Icons > Install_ (or `omarchy icons install <git url>`), and remove it again under _Appearance > Icons > Remove_. _Appearance > Icons > Update_ fetches the latest version of the sets you have installed.

To make your own, put your icons in `~/.config/omarchy/icons/<name>/`, one file per app, named after the `Icon=` line of the app's `.desktop` file (its launcher entry):

- A file ending in `.svg` is shown as it is.
- A file ending in `.svg.tpl` is drawn in the theme's colors: write `{{ icon_main }}`, `{{ icon_mark }}`, `{{ icon_paper }}`, `{{ icon_body }}`, `{{ icon_edge }}`, `{{ icon_ink }}`, `{{ icon_shadow }}`, `{{ icon_red }}` or `{{ icon_orange }}` where a color goes.
- Add a `preview.png` to show your set in the picker. Without one, Omarchy draws a preview from your icons.

The default set in `/usr/share/omarchy/icons/papercraft/` is a good place to start from. To change a single icon of the default set, put your version in `~/.config/omarchy/icons/papercraft/`.

### Boot and login

The screen that asks for your drive password when the computer starts, and the login screen, follow the theme too. Every time you switch themes, they pick up its background, text, accent, and red colors, and its own picture in place of the Omarchy logo if it has one, so there's no separate unlock design to pick. A theme can also have a picture for the shutdown screen. On Apple Silicon Macs, the drive password screen keeps Omarchy's default look whatever the theme.



### The themes


_Tokyo Night_


_Catppuccin_


_Lumon_


_Ethereal_


_Everforest_


_Gruvbox_


_Miasma_


_Hackerman_


_Jade Horse_


_Kanagawa_


_Nord_


_Matte Black_


_Vantablack_


_Ristretto_


_Afterglow_


_Flexoki Light_


_Rose Pine_


_Catppuccin Latte_


_White_


_Last Horizon_


_Lupine_


_Solitude_


_Starship_


_Bound_


_Giants_

# Chapter 40: Backgrounds

Every theme ships with its own set of backgrounds. Press `Super + Ctrl + W` to pick between the ones for your current theme. A theme with no backgrounds of its own gets one drawn from its colors: the Omarchy logo in the theme's accent color on its background color.

## Adding your own

Extra backgrounds are kept per theme, so one you add shows up only with the theme you added it to. To add one:

1. Go to _Appearance > Background > Install_ in the Omarchy menu (`Super + Space`). That brings up the folder where the backgrounds for your current theme are stored.
2. Hit `Super + Shift + F` to start another file manager, find your background, and copy it over.
3. Press `Super + Ctrl + W`, and it's included in the choices.

Adding your own to a theme that had none replaces the drawn logo background.

You can find a huge collection of cool curated backgrounds in [dharmx/walls](https://github.com/dharmx/walls).

## Video backgrounds

Backgrounds can be videos as well as stills. Drop an `mp4`, `m4v`, `mov`, `webm`, `mkv`, or `avi` file in the same folder and it appears alongside the images.

Videos are played by the OWE wallpaper engine. It decodes the video once for all monitors, plays its sound through the default audio output, and stops playback whenever nothing can see it. A video wallpaper still costs far more power than a still one.

The lock screen shows a still frame of a video background, the same way it shows a still frame of an animated GIF.

## Intros and loops

A theme can give a still background two kinds of companion video. Neither shows up in the background picker.

| | Intro | Loop |
| --- | --- | --- |
| What it is | A short video that plays once, then returns to the still | A quiet version of the same picture that keeps moving, shown in the still's place |
| File for `backgrounds/road.webp` | `backgrounds/intros/road.mp4` | `backgrounds/loops/road.mp4` |
| When it plays | At boot, when switching to a theme with that background selected, and when choosing that background. Not when refreshing a theme. | All the time, after the intro if there is one. On battery, the still shows instead, and the loop comes back once you plug in. |

Choosing _Appearance > Animations Off_ turns off both intros and loops, and Omarchy does this by default in a virtual machine. To turn off just the intros, run `omarchy theme bg intro toggle`.

# Chapter 41: Fonts

Omarchy uses one monospace font for everything: the terminal, the top bar, and anything else that asks for one. Out of the box that's JetBrainsMono Nerd Font, except on an install in Simplified Chinese, which starts with Maple Mono CN (see below).



Change it under _Appearance > Font_ in the Omarchy menu (`Super + Space`).

The list also has other popular programming fonts: Cascadia Mono (as CaskaydiaMono), Meslo LG Mono, Fira Code, Victor Mono, Bitstream Vera Mono (as BitstromWera), Iosevka, and Maple Mono CN. Pick one you don't have yet, and Omarchy downloads it before switching to it. They come in their Nerd Font versions, which add the icon glyphs the top bar and terminal rely on.

## Chinese, Japanese, and Korean

Chinese, Japanese, and Korean share many characters but draw some of them differently, so the same character looks right to one reader and foreign to another. Picking one of these languages under _Setup > Region > Language_, or its input method, sets the matching forms for you.

To choose them yourself, run `omarchy font cjk` in a terminal with one of these:

| Argument | Forms |
| --- | --- |
| `jp` | Japanese |
| `kr` | Korean |
| `sc` | Simplified Chinese |
| `tc` | Traditional Chinese (Taiwan) |
| `hk` | Traditional Chinese (Hong Kong) |
| `default` | The system's choice, which is Japanese forms |

Two things keep their own forms whatever you set: text that a web page or document marks with its own language, and the whole desktop while its language is one of these three.

For a terminal that shows Chinese, use Maple Mono CN. It draws Han characters itself, each exactly two cells wide, in the same style as its Latin letters and icons. Omarchy installed in Simplified Chinese starts with it, and switching language later doesn't change the font.

Maple Mono CN always draws Han characters in mainland China's forms. So wherever it's your monospace font, monospace Han text looks its way, and neither the forms setting above nor a page's own language tag changes that. Those only reach the other fonts.

# Chapter 42: Branding

The screensaver and the About screen both show the Omarchy logo, drawn in text characters. You can replace it with your company logo, your own art, or a few words. Both are changed under _Appearance > Branding_ in the Omarchy menu (`Super + Space`).

### Screensaver

Change the screensaver's logo under _Appearance > Branding > Screensaver_. It's an ASCII logo, so you can edit the text directly, but you can also hand it a png or svg image, and Omarchy converts that to ASCII. It looks pretty cool.



There are three entries in that menu:

- **Edit Text** opens `~/.config/omarchy/branding/screensaver.txt` in your editor. Type or paste whatever you like: ASCII art, your name, a rude word. Save and quit, and the screensaver fires up immediately so you can see it.
- **Set From Image** opens a file picker for a png or svg, converts it to ASCII, and shows you the result. Logos with a clear silhouette work far better than photos.
- **Restore Default** puts the Omarchy logo back.

### About screen

The same three options are under _Appearance > Branding > About_ for the _About_ screen you get from the Omarchy menu, and they work identically. The file is `~/.config/omarchy/branding/about.txt`, and the About window pops up after each change. The About art is converted to a smaller size than the screensaver's, since it has to fit in a window rather than fill your display.

While the window is open, a band of bright white light sweeps across the art every few seconds. Your own art gets it too, as long as every character in it is one column wide, which anything _Set From Image_ produces is. Art built from emoji or double-width characters stays still, and so does the screen if you keep a fastfetch config of your own. That's on purpose, not a bug.



### Converting images yourself

Both of the _Set From Image_ options are just calling `omarchy transcode ascii`, which you can run directly if you want control over the conversion:

```
omarchy transcode ascii ~/logo.svg ~/.config/omarchy/branding/screensaver.txt --width 100
```

It takes `--width` and `--height` in terminal columns and rows, a `--mode` of either `braille` (the default, and much finer) or `block`, a `--threshold` percentage for deciding which pixels count as part of the logo, and `--invert` for when your logo is light on a dark background. If a conversion comes out as a blob, the threshold is usually the knob to turn.

### Words instead of a logo

`omarchy ascii` draws text in Delta Corps Priest 1, the FIGlet font the Omarchy wordmark itself is drawn in, so a screensaver can say something rather than show a picture:

```
omarchy ascii "Back in five" > ~/.config/omarchy/branding/screensaver.txt
```

It takes the text as arguments, or reads it from a pipe when given none. The font has letters and spaces only, no digits or punctuation, so anything else is left out, and the command tells you which characters it dropped.

# Chapter 43: Making Your Own Theme

A theme is a folder in `~/.config/omarchy/themes`. Its heart is one file of colors, `colors.toml`, which Omarchy turns into matching configs for every app it themes. As long as your theme is inside that folder, it's included in the theme selection menu.

There are three ways to make one:

- **With an agent.** Choose _Vibe Studios > Theme_ in the agents panel, open Theme Studio from the app launcher, or run `omarchy studio theme`, and describe a look, a mood, or a place. Theme Studio draws the theme as a desktop while your agent works on it. Switch it between windows, the menu and panels, and only the wallpaper, change any color or wallpaper yourself, and press _Apply theme_ when you like it. Choose _Full theme_ to get one with everything a theme can hold: light and dark, window corners, gaps and borders, animations, see-through terminals, menus, cursors, and logos. _Add to this theme_ adds what a theme lacks, so a simple one can grow later.
- **By hand.** Copy one of the existing themes as a base (look in `/usr/share/omarchy/themes`), then tweak to your delight.
- **With Aether.** The included Aether application lets you create a new theme using a lovely GUI to play with colors and search for backgrounds. Start it from the apps grid on `Super + Alt + Space`.

### What colors.toml themes

The main file you have to tweak is `colors.toml`. It defines the color set that's used to generate configurations for:

- The entire Omarchy shell (top bar, menu, notifications, OSD, and lock screen) and Hyprland
- The terminal (Foot/Alacritty/Ghostty/Kitty) and btop
- Chrome and other Chromium browsers
- Neovim, Helix, VSCode, and Obsidian
- Qt apps, the app icons, the input method, and the screen-share picker
- The keyboard backlight
- Several AI tools (Claude, Pi, Hermes, T3 Code, Herdr)

### Light mode

If you're making a light mode theme, set `mode = "light"` at the top of your `colors.toml`. Then it'll automatically be paired with light mode for all the apps. (Dropping an empty file called `light.mode` in the root of your theme works too.)

### Boot and login screens

The screen that asks for the drive password at boot, and the login screen, draw the Omarchy logo in your theme's `accent` color on its `background`, with the password field in its `foreground` and `red` for a wrong password. There's nothing extra to ship for them, but a theme can: a `splash/unlock.png` takes the logo's place, and a `splash/shutdown.png` the shutdown screen's icon. Small images up to 320 by 200 pixels are treated as pixel art and enlarged in whole steps; larger images render smoothly at full resolution (up to 1920 by 1200 for unlock and 960 by 540 for shutdown). To make one move, add its next frames beside it as `unlock-2.png`, `unlock-3.png` and so on (or `shutdown-2.png`), up to 16 of the same size: the unlock picture plays while the drive unlocks, and the shutdown picture until the machine is off. An `unlock.png` or `preview-unlock.png` beside `colors.toml` isn't used. On Apple Silicon Macs, the drive password screen keeps Omarchy's default look whatever the theme.

### Startup sound

A theme can greet you with a sound when you log in. Add a `startup.mp3`, `startup.ogg` or `startup.wav` of about two seconds to the root of your theme; anything past two and a half seconds is cut off. Startup sounds are off until you turn them on under _Appearance > Sounds > Startup_, which also plays the current theme's sound so you can hear it. To hear it again, run `omarchy theme startup sound play`.

### Icons, cursors, a screensaver and fonts

A theme can go beyond colors and bring its own of each. They show while your theme is on, and what people had picked themselves comes back with the next one:

- `icons/` holds app icons, laid out like [an icon set](#chapter-39-themes). To use a set Omarchy already has, name it in `theme.toml` instead: `name = "Cutout"` under `[icons]`. With both, your icons go over that set.
- `cursors/` holds mouse cursors, laid out like a cursor set.
- `screensaver/` holds a `screensaver.mp4` that loops, or a `screensaver.frag` shader for the graphics card to draw.
- `fonts/` holds fonts for the bar, menus and notifications. `family`, the font's name, and `file`, its file in the folder, pick one: under `[font]` in `shell.toml` for a theme with a `colors.toml`, or under `[shell.font]` for one with a `theme.toml`, which holds the whole theme and takes the place of `colors.toml`. The terminal keeps the font people picked, unless a `theme.toml` has a `font` under `[terminal]`.

### Theming apps Omarchy doesn't cover

If you use an app that isn't in the list above, you can teach Omarchy to theme it yourself with a template. Drop a file in `~/.config/omarchy/themed/` named after the config it generates plus a `.tpl` extension, and write the config with `{{ background }}`, `{{ foreground }}`, `{{ accent }}`, `{{ red }}`, `{{ color0 }}` through `{{ color15 }}`, and the rest of the palette as placeholders. Every time you switch themes, the file is regenerated with that theme's colors.

There's a fully commented `alacritty.toml.tpl.sample` in that folder to copy from. It lists every variable you can use, plus the `_strip` and `_rgb` modifiers for apps that want their colors without the `#` or as decimal RGB. Your templates take priority over Omarchy's own, so you can also use this to override how a built-in app gets themed.

### Distributing your theme

To share your theme, put it on a public git server, like GitHub. Then people can install it using _Appearance > Theme > Install_ in the Omarchy menu (`Super + Space`) with that URL.

Name the repo `omarchy-[themename]-theme`, and the theme shows correctly as just `[themename]` in the theme selection menu after installation. That `[themename]` becomes the theme's directory name, so there are rules for it:

- It must start with a letter, a digit, or an underscore.
- The rest may hold letters, digits, `.`, `_`, `+`, and `-`.
- Capitals are lowercased for you.
- Anything else, like a space, a quote, or a non-English character, is refused at install time.

So `omarchy-tokyo-night-theme`, `omarchy-flexoki_light-theme`, and `omarchy-c++-theme` all install fine.

You can have your theme added to [the extra themes page](https://omarchy.org/themes/) by sending a pull request to [the omarchy-site repo](https://github.com/omacom-io/omarchy-site).

### What an installed theme can contain

Installing someone's theme should change what your desktop looks like, never what it runs. So Omarchy treats the two kinds of theme differently:

- **A theme you write yourself** in `~/.config/omarchy/themes` can contain whatever you like. It's your machine and your file, and Omarchy applies all of it.
- **A theme installed from someone else's repo** with `omarchy theme install` keeps everything that's color, and loses the handful of files that would run code on your machine.

What gets dropped from an installed theme, and why:

| File | Why it's dropped |
| --- | --- |
| Any `.lua` file | A theme's `hyprland.lua` is Lua your compositor runs at login |
| The terminal configs (`alacritty.toml`, `foot.ini`, `ghostty.conf`, `kitty.conf`) | A terminal config names the program your terminal starts |
| `vscode.json` | It names a VSCode extension to install |

Unless the theme has a `theme.toml`, everything else still works exactly as the theme author wrote it: `btop.theme`, `chromium.theme`, `helix.toml`, `shell.toml`, the backgrounds, the previews, and any icons, cursors, screensaver and fonts are all kept. Only what was dropped gets regenerated from `colors.toml` on your machine. So if you're distributing a theme, don't build it around those files. Put the same looks in a `theme.toml` instead, and they work for everyone who installs it.

Omarchy tells the two kinds apart by whether the theme has its own git repo inside it, which is what `omarchy theme install` leaves behind when it clones.

## One file for the whole theme

A `theme.toml` can hold everything: the colors, how see-through terminals are, the windows' layout, gaps, corners, shadows, animations, titlebars and picture frames, the bar, menu and panels, the mouse cursors, and the logo in About. It can also arrange the bar, the dock and the icons on the desktop, and yours are back when you switch to another theme. Then only the pictures sit beside it, and the older files are ignored. It can hold a light and a dark version of the theme too:

```toml
[theme]
mode = "dark"

[hyprland]
rounding = 12

[terminal]
opacity = 0.92

[dark.colors]
background = "#1a1b26"
foreground = "#a9b1d6"
accent = "#7aa2f7"
# and the rest of the palette

[light.colors]
background = "#e1e2e7"
foreground = "#3760bf"
accent = "#2e7de9"
# and the rest of the palette
```

Switch between them with `omarchy theme mode light` and `omarchy theme mode dark`. [Every setting is listed here](https://github.com/omacom/omarchy/blob/quattro/docs/theming.md#themetoml).

# Chapter 44: Configuration Files (Dotfiles)

Nearly everything about Omarchy is set in plain text files, and changing your setup means editing one of them. On Linux these are called dotfiles, because they live in hidden folders whose names start with a dot. There are two places to know:

- `~/.config` holds your files, for your changes. Updates leave them alone, except on the rare occasion an update has to restore a config to its original, and then your version is kept next to it as a `.bak.<timestamp>` file.
- `/usr/share/omarchy` holds Omarchy's own defaults. Don't edit these: they belong to the Omarchy package, so your changes are simply overwritten on the next update. To change a default, override its value in `~/.config` instead.

The easiest way in is the Omarchy menu (`Super + Space`): _Setup > Keyboard > Keybindings_, _Setup > Hardware > Input_, and _Setup > Config > [file]_ open the key configs in your editor (Plain on new installs, Neovim on machines installed before 4.6; change it under _Setup > Defaults > Editor_). When you edit a file this way, anything that needs restarting is restarted for you when you close the editor.

### The key files

| File                  | Purpose              |
| ----------------------- | --------------------- |
| `~/.config/hypr/hyprland.lua` | The main Hyprland config. Loads the Omarchy defaults plus your override files below. [Learn more about Hyprland configs](https://wiki.hypr.land/Configuring/).  |
| `~/.config/hypr/bindings.lua` | Your own hotkeys and overrides of the defaults. |
| `~/.config/hypr/monitors.lua` | Monitor settings the monitor panel doesn't cover, like rotation, extra modes, or keeping a monitor off. |
| `~/.config/hypr/input.lua` | Controls your keyboard layout, mouse, and trackpad settings. |
| `~/.config/hypr/looknfeel.lua` | Controls gaps, borders, animations, and the rest of the look. |
| `~/.config/hypr/autostart.lua` | Controls extra processes started with the session. |
| `~/.config/omarchy/shell.json` | Controls the Omarchy shell: bar position, layout, and widgets, plus screensaver, lock, and idle timings. |
| `~/.config/foot/foot.ini` | Controls your terminal (foot is the default). |
| `~/.XCompose` | Defines your quick-access emoji and name/email autocomplete. Make sure to run `omarchy restart xcompose` after making changes. |

If you end up making a lot of changes to tweak your own setup, it's a good idea to back up all these dotfiles. [Stow is a great way to do that](https://www.youtube.com/watch?v=NoFiYOqnC4o).

### Resetting to the defaults

If you make a mess of your configuration, there are three levels of undo, from mild to drastic:

| What | How | What it does |
| --- | --- | --- |
| One config | _Update > Config_ in the Omarchy menu | Resets the config you pick to Omarchy's default |
| All configs | `omarchy reinstall configs` | Resets every config to the default |
| Configs and packages | `omarchy reinstall` | Reinstalls all the default Omarchy packages, puts you on the stable channel (edge on Apple Silicon), downgrades any packages that are too new, and resets all the configuration files |

All three overwrite your own changes to the configs they reset, so copy anything you want to keep first.

If the problem came from an update rather than your own edits, [roll back to a snapshot](#chapter-48-system-snapshots) instead.

### Changing a hotkey

You can change just about every default from `~/.config`, like the default hotkeys. Edit `~/.config/hypr/bindings.lua` to, say, replace [Obsidian](https://obsidian.md/) with [Joplin](https://joplinapp.org/) (install with `omarchy pkg add joplin-bin`):

```lua
o.rebind("SUPER + SHIFT + O", "Joplin", "joplin-desktop")
```

`o.rebind` removes the existing binding before adding its replacement. It takes the same arguments as `o.bind`, including launch helpers and binding options. Use `o.bind` to add a binding, or `hl.unbind` to remove one without replacing it.

### Starting your own apps with the session

If you want something to run every time you log in, like a sync daemon, a chat app, or your own script, put it in `~/.config/hypr/autostart.lua`:

```lua
o.launch_on_start("my-service")
```

That starts the command as part of the session, so it's properly cleaned up when you log out again.

### Adding your own shell exports, functions, and aliases

Omarchy ships with a bunch of ergonomic aliases and helpful functions, but it's very common to want to add your own. Add aliases, functions, and exports in `~/.bashrc`. This file will not be overwritten on updates. If you want to change any of the Omarchy defaults, you can also safely do it here.

### Setting environment variables for the desktop

Variables that the whole desktop should see, including graphical apps, belong in files under `~/.config/uwsm/env.d/`. The Omarchy session helper reads these Bash files before starting Hyprland. Keep a working terminal open while editing them. To disable an override, move it out of `env.d`. See [login recovery](#my-password-is-accepted-but-i-return-to-the-login-screen) if a change prevents login.

### Adding your own menu entries

The Omarchy menu (`Super + Space`) can be extended with your own rows by editing `~/.config/omarchy/extensions/omarchy-menu.jsonc`. Entries are keyed by a dotted id, and the id is what places them in the tree, so `personal` shows up on the root menu and `personal.notes` shows up inside it:

```jsonc
"personal": {"icon":"","label":"Personal"},
"personal.notes": {"icon":"󰎞","label":"Notes","action":"omarchy-launch-editor ~/notes"},
```

Reuse an existing id and you override that row instead of adding a new one. The file ships with all the available fields documented as comments.

### Running scripts on system events

Omarchy fires hooks at a handful of moments, and you can hang your own scripts off them. They live in `~/.config/omarchy/hooks/<event>.d/`, one directory per event, and every file in there that doesn't end in `.sample` runs with bash, as your user, when the event happens:

| Event | When it runs |
| ----- | ------------ |
| `post-boot` | Right after the desktop has started |
| `post-update` | Near the end of `omarchy update`, after packages, migrations, and service restarts, before mise tools are updated |
| `pre-refresh-pacman` | After `omarchy refresh pacman` re-syncs the package config, before it updates packages; a channel switch runs it during that same refresh step |
| `theme-set` | After a theme change (theme name in `$1`) |
| `font-set` | After a font change (font name in `$1`) |
| `battery-low` | When the battery gets low (percentage in `$1`) |

Each of those directories already holds a `.sample` file showing the shape of a hook. Drop the `.sample` from the name to put it to work. To install a script you've written elsewhere, use `omarchy hook install post-boot ~/my-hook`, which copies it in and makes it executable.

Two notes for the package hooks:

- `pre-refresh-pacman` is where custom repositories or `IgnorePkg` lines belong, since it runs before the package transaction.
- A hook that uses `sudo` won't ask for your password again: `post-update` runs while `omarchy update`'s sudo authorization is still fresh, and `pre-refresh-pacman` runs right after `omarchy refresh pacman` has used sudo itself.

### Hacking on Omarchy itself

Look, this is your computer. You can do whatever you want with it. But if you insist on changing the internal Omarchy files, don't edit `/usr/share/omarchy`. Switch to the dev channel via _Update > Channel > Dev_ instead. That links Omarchy to a git checkout of the source code in `~/omarchy`, which you're free to change to your heart's content. Ain't nobody here to tell you what to do!

# Chapter 45: Common Tweaks

These are the small changes people most often make to Omarchy. For where the config files live and how they work, see [configuration files](#chapter-44-configuration-files-dotfiles).

Occasionally a system update has to restore a config to its original condition. If this happens, your changes aren't lost, but put in a `.bak.<timestamp>` file next to the original.

If you screw something up, you can restore an individual config via _Update > Config_ in the Omarchy menu (`Super + Space`). If you _really_ screw everything up, see [resetting to the defaults](#resetting-to-the-defaults).

### Reveal all tray icons all the time

By default, tray icons, like Dropbox, 1Password, or Steam, are hidden behind the tray expander arrow in the top bar, which reveals them when you hover it. If you'd like to have them exposed all the time, right-click the expander arrow to open the tray icon manager, then pin the icons you want to keep visible. You can also hide the ones you never want to see.

### Rounded window corners

Omarchy's default design is one of square corners, but if you like to soften that up a bit, pick _Appearance > Windows > Corners > Rounded_ in the Omarchy menu, or run `omarchy hyprland corners rounded`. _Theme_ goes back to whatever the theme uses.

To pick your own radius, stay on _Theme_ (`omarchy hyprland corners theme`), since Rounded and Sharp load after your config and override it. Then uncomment rounding in `~/.config/hypr/looknfeel.lua`:

```lua
hl.config({
  decoration = {
    -- Use round window corners.
    rounding = 8,
  },
})
```

### Remove window gaps

On laptop displays, some people prefer not to waste any pixels on window gaps (or even a top bar, which you can toggle off with `Super + Shift + Space`). Turn all gaps and borders off with _Appearance > Windows > Gaps Off_ in the Omarchy menu, or `Super + Shift + Backspace`. They stay off until you turn them back on.

### Making things easier to see

Omarchy has a handful of settings for when the screen is hard to read or too busy:

- **Zoom the whole screen.** `Super + Ctrl + Z` zooms in on where the pointer is, and the view follows the pointer as you move. Press it again for more, and `Super + Ctrl + Alt + Z` to zoom all the way back out.
- **Bigger text everywhere.** The display panel in the top bar has a text size setting that scales text in Omarchy's own menus and panels, in apps, and in terminals, without making everything else bigger. `omarchy display text size 16` does it from a terminal, and `omarchy display text size reset` goes back.
- **Bigger everything.** `Super + /` steps the display scaling up and `Super + Alt + /` steps it down. See [monitors](#chapter-34-monitors).
- **No motion.** _Appearance > Animations Off_ in the Omarchy menu turns off animations, blur, and shadows.
- **Solid windows.** _Appearance > Windows > Opacity > Opaque_ stops anything showing through behind what you're reading.
- **Dictation instead of typing.** Hold `Right Alt` and talk. See [dictation](#chapter-15-text-extraction--dictation).

Omarchy doesn't come with a screen reader, an on-screen keyboard, or sticky keys.

### Language and region

Omarchy speaks 50 languages, the same set as omarchy.org, and English is the default. To switch, open the Omarchy menu and go to _Setup > Region > Language_, or run `omarchy language <code>` in a terminal (`omarchy language list` shows the codes). The menu, desktop, and Omarchy's own notifications change language immediately, and every app you open afterwards follows too. Apps that were already open switch once you restart them.



To keep the language but write dates, times, numbers, money, units and paper sizes the way another region does (English with European dates and a 24-hour clock, say), pick a region under _Setup > Region > Formats_, where each choice shows a sample, or run `omarchy region formats <code>` (`omarchy region formats list` shows the codes). _Same as language_ goes back to the language's own formats. Like a language switch, it reaches the apps you open afterwards.

Omarchy comes in two editions. The China edition has Omarchy's China mirrors (the servers updates download from), and apps that work in mainland China in place of blocked ones, with their hotkeys. The global edition is everything else. The installer picks the China edition from a mainland China timezone.

To switch, pick _China_ or _Global_ under _Setup > Region > Edition_, or run `omarchy region set cn` or `omarchy region set global`. It adds the edition's apps and hotkeys and updates the system from its mirrors straight away; developer tools such as npm, pip and Go follow after your next restart.

# Chapter 46: Shell Plugins

Almost everything you see on the Omarchy desktop is a plugin: the top bar and each widget on it, the panels that drop down from it, the full-screen overlays like the emoji picker and the clipboard manager, the Omarchy menu itself, the lock screen, and the background services that watch your battery and warm your screen up at night. They all run inside one long-lived program called `omarchy-shell`, built on Quickshell.

That matters to you because it means you can turn pieces of the desktop off, swap them out, add ones other people have made, or write your own, without touching a line of Omarchy's source.

There are two kinds:

- **Built-in plugins** ship with Omarchy and live in `$OMARCHY_PATH/shell/plugins/`. Their ids all start with `omarchy.`, like `omarchy.clock`, `omarchy.network`, and `omarchy.notifications`. That prefix is reserved, so nobody else's plugin can claim it.
- **Third-party plugins** are anything you add yourself, your own experiments or something you found online. They live in `~/.config/omarchy/plugins/`, and get a more limited view of the shell than the built-ins do.

## Seeing what you have

```
omarchy plugin list
```

That prints every plugin with its id, whether it's enabled, whether it's built-in or third-party, its kinds, and its display name. Add `--json` if you're feeding it to something else.

## Turning them on and off

Use _Setup > Plugins_ in the Omarchy menu (`Super + Space`), which has Enable, Disable, Add, Clone, and Remove, each with a picker that only offers the plugins that make sense for that action. Or from the terminal:

```
omarchy plugin enable omarchy.tailscale
omarchy plugin disable omarchy.weather
```

The bar itself is a plugin with no off state. There's always exactly one bar, so you replace it by enabling another one. Where widgets sit on the bar is covered in [the top bar](#chapter-9-the-top-bar).

Omarchy's desktop authorization prompts (Polkit) need the lock screen to confirm that you're unlocked. If you disable `omarchy.lock` without a working replacement, the desktop rejects requests without showing a prompt, even while you're using the desktop. Run `omarchy plugin enable omarchy.lock` and retry the action. This doesn't change how `sudo` works in a terminal.

## Adding a plugin someone else made

Start at [plugins.omarchy.org](https://plugins.omarchy.org), the marketplace for Omarchy shell plugins. A third-party plugin is just a git repo with a `manifest.json` at its root, so you add one with its URL, from _Setup > Plugins > Add_ or the terminal:

```
omarchy plugin add https://github.com/acme/omarchy-weather.git --enable
```

Before it does anything, it shows you the URL and asks you to confirm. Take that seriously: a plugin is unsandboxed code running inside your desktop, with everything your user account can reach. Omarchy keeps its authentication services out of a third-party plugin's reach, but that's the only wall. Only add repos you're willing to run, and read them before you enable them.

Adding a plugin only copies files. It downloads the repo, checks that it's a valid plugin, refuses if another plugin already claims the same id, and moves it into `~/.config/omarchy/plugins/<id>/`. It never runs anything from the plugin, never executes an install hook, and never asks for sudo. Without `--enable` it asks whether you want it on now, and you can say no and go read the code first.

To say where a bar widget goes, give it a placement: `--section tray`, `--index 2`, or `--before`/`--after` another widget. That turns it on right there, without asking.

### Updating

```
omarchy plugin update acme.weather
omarchy plugin update
```

With no id it updates every plugin you added from git. It shows you the diff before applying it and refuses updates that would overwrite local edits or ignored files. It validates the update together with any retained local edits before changing the installed copy. If validation fails, the installed version and local edits stay as they were.

### Removing

```
omarchy plugin remove acme.weather
```

Removal disables the plugin first, then deletes it if it came from git (the repo is still online), or unlinks it if it's a symlink. A hand-made plugin folder with no git repo is moved to a timestamped backup inside the plugins directory instead of being deleted outright.

## Cloning a built-in to modify it

This is my favorite part. If you want to change how a built-in widget behaves, don't edit the files under `$OMARCHY_PATH`. Those belong to the package and the next update will overwrite them. Clone it instead:

```
omarchy plugin clone omarchy.clock
```

That copies the whole plugin into `~/.config/omarchy/plugins/dhh.clock` (your username, not mine), renames it to "My Clock", enables it, and switches the shell over from the built-in to your copy, keeping an existing bar widget's position and settings. Add `--edit` to open the new directory in your `$EDITOR` right away, which is what the menu's _Setup > Plugins > Clone_ does for you.

The username prefix keeps your clone's id yours, so sharing it doesn't collide with anyone else's. Anything that referred to `omarchy.clock` is routed to your clone, so nothing else needs updating. And if you make a mess of it, `omarchy plugin remove dhh.clock` puts the built-in back.

Saving a file anywhere under `~/.config/omarchy/plugins/` reloads the plugin automatically, so you can leave the editor open and watch your changes land.

## Writing your own

A plugin is a directory with a `manifest.json` and some QML, the language Quickshell interfaces are written in. The manifest declares `schemaVersion: 1`, an `id`, `name`, `version`, one or more `kinds`, and an `entryPoints` object pointing at the QML file for each kind:

| Kind | What it is |
|------|------------|
| `bar-widget` | A component the active bar can drop into a section |
| `panel` | A persistent or summoned floating window |
| `overlay` | A fullscreen overlay |
| `menu` | A summoned menu surface |
| `service` | A headless singleton with no UI |
| `bar` | A full bar that replaces the built-in one |

A plugin can declare several kinds at once: the media plugin is both a `service` and a `bar-widget`. Bar widgets get an extra `barWidget` block with a display name, a category, an optional `defaultSection`, and `allowMultiple`, which says whether it makes sense to have more than one on the bar. Most widgets set it to `false`; spacers and indicators set it to `true`.

Before you publish anything, check it:

```
omarchy plugin validate ./my-plugin
```

That runs the same checks the shell does at load time: the schema version, the required fields, an id that isn't reserved, entry points that are safe relative paths and actually exist, an entry point for every kind you claimed, and no symlinks anywhere inside the folder.

For plugin development, see the [shell reference](https://github.com/omacom/omarchy/blob/quattro/docs/omarchy-shell.md) and [first-party plugin catalog](https://github.com/omacom/omarchy/blob/quattro/shell/plugins/README.md).

### What third-party plugins can and can't do

- A third-party plugin gets an interface scoped to its own service and lifecycle, without direct access to authentication services. Visual plugins still share the shell's QML scene, and all plugin code runs with everything your user account can reach.
- A clone of a built-in keeps only the configuration and UI calls its original needed.
- A replacement bar can show installed widgets, but a third-party widget that depends on its own background service may have reduced functionality there, because the bar isn't allowed to request another plugin's live service. Switch back to the built-in `omarchy.bar` if such a widget needs its companion service.

### How enabled state is stored

Enabled state lives in `~/.config/omarchy/shell.json`. A third-party plugin is enabled exactly when its id appears somewhere in that file: as a bar layout entry, as an entry in `plugins[]`, or as `bar.id`. Built-in plugins that aren't bar widgets are the other way around: they're on by default and only turn off by being listed in `disabledPlugins[]`.

## Sharing yours with the world

Once you've made something you like, put it in a public git repo. That's the whole distribution mechanism: anyone can then run `omarchy plugin add` against your URL and have it running in seconds.

To help people actually find it, list it at [plugins.omarchy.org](https://plugins.omarchy.org). It's also the first place to look when you're wondering whether someone has already built the widget you're about to write. Browse it before you start!

# Chapter 47: Updates

One menu entry keeps everything current: _Update > Omarchy_ in the Omarchy menu (`Super + Space`), or `omarchy update` in the terminal. It updates Omarchy itself and every package on the system, and takes a [snapshot](#chapter-48-system-snapshots) first, so a bad update is never more than a restart away from being undone.

When a new release is out, a circle arrow icon appears to the right of your clock. Click it and the update process will start.



### What an update does

Omarchy itself is installed as regular pacman packages (pacman is Arch's package manager) from the [Omarchy Package Repository](https://github.com/omacom-io/omarchy-pkgs). An update:

1. Takes a snapshot of the system as it is.
2. Installs [the latest Omarchy release](https://github.com/omacom/omarchy/releases) and updates all system packages from the [Omarchy Arch Mirror](https://github.com/omacom-io/omarchy-mirror).
3. Runs any pending migrations, the small scripts that bring your existing setup in line with the new release.
4. Updates packages from the [AUR](https://aur.archlinux.org/), if you've installed any.

### Don't update with pacman or yay directly

If you're already familiar with Arch, you might be tempted to just run `pacman -Syu` or `yay -Syu` yourself. But then you'd miss the snapshot, migrations, and configuration updates that Omarchy runs together with new packages. That's why Omarchy stops a direct system upgrade and points you to `omarchy update` instead. (If you really know what you're doing, the guard will tell you how to bypass it for a single transaction.)

### Rolling back bad updates

If you have a problem after an update, roll the system back to the snapshot taken just before it. Pick _System > Snapshots_ in the Omarchy menu, or hold `Space` while the machine starts, and choose the snapshot from before the update. On older installs that boot with Limine, press any key as Limine starts and pick the snapshot there. See [system snapshots](#chapter-48-system-snapshots) for the full procedure, including what to do when the machine won't start at all.

If it's your configuration files that are broken rather than the update, see [resetting to the defaults](#resetting-to-the-defaults).

### Firmware updates

Your packages aren't the only thing that goes stale. Many laptops and peripherals ship BIOS, SSD, and dock firmware through the Linux Vendor Firmware Service, and _Update > Firmware_ in the Omarchy menu will fetch and install whatever your hardware has waiting. It installs `fwupd` the first time you run it. Plenty of firmware can only be written during a reboot, so don't be surprised to be asked for one.

When you need to change a setting in the BIOS itself, hold `Alt` in the system menu (`Super + Escape`) and _Reboot_ turns into _Reboot to BIOS_, which restarts straight into the firmware setup without having to catch the right key at boot. From the terminal, it's `omarchy system firmware`.

### Four channels

A channel decides how fresh your updates are. Most people should stay on stable.

| Channel | What you get | Who it's for |
| --- | --- | --- |
| stable | The [official releases](https://github.com/omacom/omarchy/releases/), plus the [stable Omarchy Arch mirror](https://github.com/omacom-io/omarchy-mirror), which runs one month behind the latest Arch packages so new incompatibilities are caught before they cause you problems | Everyone. New installations start here (edge on Apple Silicon, where you can pick stable under _Update > Channel_). |
| RC | The release candidate of the next major release, for final validation | Anyone who wants to help with final polishing. Come hang out in #omarchy-release-candidates on the Discord. |
| edge | The latest Omarchy development builds, and the latest Arch packages as soon as they're available | People experienced with Linux who know how to recover a system that has problems, and want to help spot issues early. |
| dev | Omarchy linked directly to a git checkout of the source code in `~/omarchy`, combined with the edge packages | Experienced Linux users working directly on Omarchy, and willing to tolerate breakage. |

Switch between channels using _Update > Channel_ from the Omarchy menu, or `omarchy channel set <stable|rc|edge|dev>` in the terminal, with `omarchy channel current` to see where you are.

### Switching kernels

The kernel is the core of Linux, the part that talks to your hardware. Omarchy boots its own `linux-omarchy` kernel, but you can keep others installed next to it, like the stock Arch `linux` kernel or an experimental build you're testing.

When there's more than one, _Update > Kernel_ in the Omarchy menu lists them with a check next to the one that boots by default. Pick another, enter your password once, and it'll boot after the next restart. The other kernels stay in the boot menu, so you can still pick one by hand if the new default gives you trouble.

In the terminal:

- `omarchy kernel` shows the current default.
- `omarchy kernel list` shows what's installed.
- `omarchy kernel set <kernel>` switches.

# Chapter 48: System Snapshots

A snapshot is a saved copy of your system that you can boot back into when something breaks. Omarchy takes one automatically before every update, so a bad update is never more than a restart away from being undone. You can take your own at any time with `omarchy snapshot create`.

A snapshot covers the system, not your own files. It brings back the root filesystem, which is where the operating system and its packages live, but not `/home`. So it's the fix for a broken system update, and not a way to recover lost personal files. For those you need a backup of your own: see [snapshots are not backups](#snapshots-are-not-backups).

## Which bootloader do you have?

The bootloader is the small program that starts Omarchy when the machine turns on, and it's also where snapshots are listed at boot. Omarchy uses one of two, and the steps differ. Run `omarchy boot backend` to see which you have:

| It prints | You have | Found on |
| --- | --- | --- |
| `systemd-boot` | systemd-boot | New UEFI installs |
| `limine` | Limine | Older installs, BIOS machines, and Intel Macs |

## With systemd-boot

1. **Boot the snapshot.** Pick _System > Snapshots_ in the Omarchy menu (`Super + Space`) and choose the snapshot you'd like to boot into. The machine restarts into it once. If the system won't start far enough for that, hold `Space` while the machine starts to see the boot menu, where every snapshot is listed newest first with its Omarchy version and date.
2. **Try it out.** A snapshot boots with a temporary layer on top, so you can use it as normal, but anything you change is gone at the next reboot.
3. **Make it your system.** Click the notification that appears when you log in, pick _System > Snapshots > Restore This Snapshot_, or run `omarchy snapshot restore`. The restore happens while the machine restarts.

The system as it was before the restore stays in the boot menu as _Before restore_, and `omarchy snapshot restore backup` puts it back.

From the terminal:

| Command | What it does |
| --- | --- |
| `omarchy snapshot list` | Lists the snapshots you can boot |
| `omarchy snapshot boot 12` | Restarts into snapshot 12 once |
| `omarchy snapshot restore 12` | Makes snapshot 12 the system at the next restart |
| `omarchy snapshot restore --cancel` | Changes your mind before that restart |

## With Limine

1. **Open the boot menu.** It stays hidden by default, so press any key as soon as Limine starts to bring it up.
2. **Boot the snapshot.** Choose the snapshot you'd like to boot into based on the date and version. The version of Omarchy at the time of the snapshot is shown in the bottom left corner.



3. **Make it your system.** Once you're logged in, a notification pops up telling you that you're in a bootable snapshot. Click it to start the restore, or run `omarchy snapshot restore`.



A Limine install moves to systemd-boot when you run _Setup > Security > Secure Boot_ (see [Secure Boot](#secure-boot)). That move can't be undone and deletes the snapshots taken before it, so make sure you don't need any of them first.

## What a restore doesn't touch

Because `/home` isn't rolled back, two things can surprise you after a restore:

- **Your `~/.config` directory is kept as-is.** If you're rolling back to an earlier version of a library or application that stores its configuration files in a newer format, you'll have to sort that out manually.
- **Omarchy's record of which migrations have run is kept too.** It lives in your home directory, so migrations that ran after the snapshot was taken stay marked as done, even though the changes they made to the root filesystem have been rolled back, and the next `omarchy update` won't run them again. So if you update again after a restore and something an earlier update had set up is still missing, that's the likely reason.

## Snapshots are not backups

Snapshots protect the system, not your work. They don't include your home directory, and they live on the same drive as everything else, so they can't bring back a file you deleted, and they're gone if the drive dies or the laptop is stolen. Omarchy doesn't back up your files for you. You have to pick a way and set it up.

The things worth keeping are all in your home directory: your documents, pictures, and projects, your settings in `~/.config`, and your keys in `~/.ssh`. Three easy ways to keep a second copy:

- **Sync to the cloud.** Install Dropbox with _Install > Service > Dropbox_ and keep your documents in its folder. See [commercial apps and services](#chapter-22-commercial-apps--services).
- **Copy to an external drive.** Plug it in and check where it appears in Files. If it mounts at `/run/media/$USER/Backup`, run `rsync -a ~/ "/run/media/$USER/Backup/home/"`. Later runs copy changed files and keep files you've deleted from the laptop. Use an encrypted drive if you're copying sensitive files such as SSH keys.
- **Copy to another machine.** The same `rsync` works over SSH: `rsync -a ~/Work/ nas:Work/`. For a folder you want mirrored continuously as you work, see `rsw` in [shell functions](#chapter-28-shell-functions).

Code is safest pushed to a git remote. For which settings files are yours to keep, see [dotfiles](#chapter-44-configuration-files-dotfiles).

Whichever you pick, a backup that sits in the same bag as the laptop only covers half of what can go wrong.

# Chapter 49: Security

Omarchy takes security extremely seriously. This is meant to be an operating system that you can use to do _Real Work_ in the _Real World_, where losing a laptop can't lead to a security emergency. Out of the box, with nothing for you to set up:

- **The current Omarchy ISO encrypts your system and files.** It uses LUKS, the standard Linux disk encryption. Your disk password protects your files if your computer is lost or stolen. Older installs may have been set up without encryption.
- **The firewall is on.** All incoming traffic is blocked except the little a home network needs. See [the firewall](#the-firewall).
- **Security fixes arrive quickly.** Arch, the distribution Omarchy is built on, is a rolling distribution, so a fix for any vulnerability is available as soon as it's packaged. Run `omarchy update` and you have it.
- **Your software comes from a short list of sources.** See [where your software comes from](#where-your-software-comes-from).

The rest of this chapter is what you can change: your passwords, when the machine asks for them, how to hand a machine on, and Secure Boot. For fingerprint and FIDO2 login, see [hardware authentication](#chapter-38-hardware-authentication).

## Changing your passwords

An encrypted install has two passwords: one unlocks the drive at boot, the other is for login and `sudo`. Setup makes them the same, and _Update > Password_ in the Omarchy menu (`Super + Space`) changes both together, so they stay the same. It asks for the current drive password, then the new one, changes the drive's, and then sets your login password to match.

- On a machine without drive encryption, it changes just your login password.
- If a change is interrupted, run _Update > Password_ again. It asks for the password that unlocks the drive now, finishes the change, and sets your login password to it.
- To change the password of another encrypted drive, run `omarchy drive password` in a terminal.

## Sharing a computer

_Setup > Users > Add_ gives someone else an account on your computer. Everyone picks a password of their own, and that password is all it takes to say who you are: type yours when the computer starts and it opens your desktop, type theirs and it opens theirs. The login screen works the same way.

To change person, lock the screen and have them type their password. Your desktop stays open behind theirs, and comes back as you left it when you lock theirs and type yours. The people icon at the right end of the top bar shows who is signed in and how much space everyone's files take; picking someone there locks the screen for you. Shutting down or restarting warns you when somebody else is still signed in.

- **Administrators** can change the system and add or delete people. **Standard** users can't.
- Each password must be different from everyone else's. An administrator can set a new one for anybody under _Setup > Users_. Standard users change their own under _Update > Password_, unless the computer is encrypted, where an administrator does it.
- On an encrypted computer every person's password opens the disk, so the disk is only as safe as the weakest of them. Accounts keep people out of each other's files in everyday use, but someone who can open the disk and knows how can read everything on it, so share a computer with people you trust.
- Disk Lock (below) works for one person. Adding a second turns it off, along with its recovery key.
- When you delete someone, their password stops opening the disk. You can keep their files, which then become yours.

## Passwordless sudo

Sometimes you want `sudo` to stop asking, most often when an AI agent is doing a long stretch of system work for you. _Setup > Security > Passwordless Sudo_ turns that on, and it stays on, across reboots too, until you turn it off. A warning icon, red in most themes, sits beside the other indicators in the top bar the whole time. Click it, or run the command again, to turn passwordless sudo off. From a terminal, it's `omarchy security passwordless sudo`.

If the command reports an authorization or cleanup error, resolve it before trying again: an error does not mean passwordless sudo is off.

Be clear-eyed about this one: while it's on, anything running as your user can do anything as root without being asked. That's the whole point, and it's also the whole risk.

## Disk lock

On a computer with a TPM 2.0 security chip, _Setup > Security > Disk Lock_ ties your encrypted disk to this computer. You still type the same disk password at startup, but it only works together with the chip, so someone who takes the disk out, or copies it, can't open it with the password alone. A new install normally turns this on by itself when the computer supports it, but leaves it off on an encrypted disk you prepared yourself.

Turning it on gives you a recovery key, unless the disk already has one. Save it in your password manager: it opens the disk if the chip is ever reset or replaced. Pick Disk Lock again to turn it off, which you should do before moving the disk to another computer or replacing the motherboard. In a terminal, `omarchy security tpm` does the same.

## Passwordless login

Some machines have to start with nobody there to type the disk password: a remote machine, a home server, or one you've handed to an agent. _Setup > Security > Passwordless Login_ puts a key that unlocks the disk into the boot image, so the machine boots straight to your desktop. Waking from sleep or from an idle screen stops asking for your password too, so you're only asked when you locked the screen yourself. It stays on, with a warning icon in the top bar, until you click that icon or run it again to turn it off, which removes the key from the disk.

While it's on, the encryption no longer protects the machine against someone who takes it: the key travels with it. Turn it on only for as long as you need it. (For hands-off installs of such machines, see [unattended installs](#chapter-6-unattended-installs).)

## SSH keys

Every computer with a TPM, the security chip built into most laptops since 2016, can have an SSH key of its own, bound to that chip. Nothing secret is ever copied between your computers, and losing a laptop means removing one key. Run `omarchy security ssh key` to see this computer's public key. The first time, it creates one.

The key works without a passphrase or a prompt, and its file is useless on any other machine, so it can't be copied off and used elsewhere. A program running as you on this computer can still use it while it runs. TPM keys are ECDSA, not Ed25519, which GitHub and OpenSSH both accept.

A computer without a TPM, such as an Apple Silicon Mac, gets no key from Omarchy. Bring your own, with a passphrase.

To use the key between your computers, sign in with `gh auth login` to show Publish and Revoke in the SSH menu.

1. Pick _Setup > Security > SSH > Publish Key to GitHub_ on each computer, or run `omarchy security ssh publish`. It creates the key if there isn't one yet, copies it, and opens GitHub's page for adding it. Title it with the computer's name, so you can tell them apart. That's also what lets you `git push` over SSH.
2. On a computer you want to log in to, pick _Setup > Security > SSH > Allow Logins_ and choose to grab your keys from GitHub.
3. When you add or retire a computer, pick _Setup > Security > SSH > Sync Keys from GitHub_ (or run `omarchy security ssh sync`) on the ones you log in to. It adds the keys published since and removes the ones you've deleted from GitHub. Keys you added by hand are left alone. Each account is pinned to its GitHub account ID, so if someone else ever takes over your username, sync refuses rather than let their keys in. After renaming your own account, sync the new name.

To retire a computer, or cut off one you've lost, pick _Setup > Security > SSH > Revoke Key on GitHub_ (or run `omarchy security ssh revoke`). It opens GitHub's page of your keys and shows this computer's fingerprint, so you can delete the right one, then sync as in step 3. If you delete the last key on your GitHub account, sync refuses rather than lock you out, so remove its `github:` line from `~/.ssh/authorized_keys` by hand.

If every key on a synced account already has local SSH restrictions, sync records its GitHub account ID in a `# omarchy-ssh-sync` comment in `~/.ssh/authorized_keys`. Remove that comment to stop syncing while keeping your restricted keys.

GitHub removes keys that haven't been used with it for a year. A computer that only ever logs in to your other computers will drop off that way, and the next sync removes its access.

## SSH agent

On a computer with a TPM, Omarchy runs an SSH agent out of the box: the TPM agent, which holds this computer's key. Other keys you add with `ssh-add` go on to OpenSSH's own agent behind it, so one agent serves both, and you type a key's passphrase once per login.

If you set up the older gcr agent before, Omarchy left it alone. Pick _Setup > Security > SSH > Switch to TPM_ to move over, then log out and back in. It creates this computer's key, and if `~/.ssh/config` sends ssh to gcr, it points that line at the TPM agent and keeps the old file as `~/.ssh/config.bak`. Run `ssh-add path/to/private-key` after each login to unlock a key that gcr used to unlock from your keyring.

If you use 1Password for SSH, its `IdentityAgent` line in `~/.ssh/config` sends ssh past this computer's key, and `omarchy security ssh key` says so. Remove that line to use the TPM key, or keep both: `~/.config/systemd/user/ssh-tpm-agent.service.d/10-omarchy.conf` shows how to let the TPM agent reach 1Password's keys too.

## The firewall

The firewall is on by default and blocks all incoming traffic, with a few exceptions:

| Allowed in | Why |
| --- | --- |
| Port 53317 | [LocalSend](https://localsend.org/) file sharing |
| Multicast DNS (port 5353) | Lets printers and other devices on your network find each other. It also announces your computer's name there. |
| Ping, DHCP, and UPnP discovery | UFW's standard allowances, including getting an address from your router |
| DNS queries from Docker containers | Accepted only at the Docker bridge address (172.17.0.1), the computer's own resolver, from the private address ranges Docker gives its containers |

Two more things are locked down that you might expect to be open:

- **SSH is off** until you turn it on via _Setup > Security > SSH > Allow Logins_, which authorizes your SSH key, turns off password logins, and only then opens port 22 (rate limited against brute force). _Stop Logins_ in the same menu turns it off again.
- **Docker can't open ports to the world by accident.** Omarchy uses the [ufw-docker](https://github.com/chaifeng/ufw-docker) setup to keep your containers from being exposed.

## Where your software comes from

By default, Omarchy only relies on packages from Arch's own core/extra/multilib repositories (Arch Linux ARM's on ARM machines) and its own Omarchy Package Repository. The built-in browser and editor installers also use these repositories. You can still install software from the AUR using _Install > AUR_.

Omarchy's distribution infrastructure (the ISOs, the Omarchy packages, the Arch mirror) is hosted on Cloudflare's CDN, behind its DDoS protection, which keeps it available. Everything is signed, see [signing keys](#signing-keys).

## Passing on a machine you've already used

If you're handing your machine over to someone else, you don't have to reinstall it. Run _Remove > Factory Reset_ in the Omarchy menu, type `reset` to confirm, enter your drive encryption password if asked, and reboot.

That wipes every user account and everything in `/home`, throws away all the packages and system changes you made since installation, and clears the machine's identity: network connections, host keys, and all. What comes back up is the setup wizard from the first boot, ready for its new owner to enter their own name and a password, which also unlocks the drive if it's encrypted.

Three things to know first:

- It works by restoring the baseline [snapshot](#chapter-48-system-snapshots) the installer takes, so it's only available on machines installed from the Omarchy ISO.
- Factory reset is not a secure erase. On an unencrypted drive it deletes your files, and on an encrypted one it changes the password without re-encrypting what was there. If the data was sensitive, use the drive manufacturer's secure erase procedure before reinstalling and handing the machine over.
- If you turned on Secure Boot, [turn it off](#turn-off-secure-boot) before the reset. A machine that was moved to systemd-boot for Secure Boot goes back to its original bootloader, so its next owner sets Secure Boot up from the start.

## Signing Keys

Every Omarchy ISO and package is signed, so you can check that what you downloaded is what Omarchy published. The public key for all ISO signatures and Omarchy repo packages is `40DFB630FF42BCFFB047046CF0134EE680CAC571` ([verify at openpgp.org](https://keys.openpgp.org/search?q=pkgs%40omarchy.org)). The `omarchy/omarchy-keyring` package contains it as well, and is how any future key change reaches your machine.

You can find the signature for any ISO release by adding `.sig` to its URL, like `https://iso.omarchy.org/omarchy-x.x.x-x86.iso.sig`, `https://iso.omarchy.org/omarchy-x.x.x-aarch64.iso.sig`, or `https://iso.omarchy.org/omarchy-x.x.x-snapdragon.iso.sig`. The China edition's ISOs start with `omarchy-cn` instead, like `https://iso.omarchy.cn/omarchy-cn-x.x.x-x86.iso.sig`.

## Secure Boot

Secure Boot makes your computer check that the bootloader (the small program that starts Omarchy) and the kernel are signed before it starts them, so nothing tampered with can load at boot. You don't need it for everyday use, but some games do, like [Fortnite](#fortnite).

It works on most Intel and AMD PCs, and on UEFI ARM64 machines with TPM 2.0, ARM SMMU, and the signed ARM64 kernel (`linux-omarchy-efi-signed`, such as supported Snapdragon laptops). It isn't available on Macs, the Raspberry Pi, the Steam Deck, or ARM machines without TPM 2.0 or UEFI Secure Boot key management.

The easiest way to set it up is _Setup > Security > Secure Boot_ in the Omarchy menu (`Super + Space`), which guides you through setup and reopens after each reboot. If that menu item isn't there, Secure Boot isn't available on this install. The steps below are the same thing done by hand. On MSI boards, also check the firmware preset in step 4 of [Turn on Secure Boot](#turn-on-secure-boot).

Several steps happen in your UEFI settings, the firmware setup screen that used to be called the BIOS. `systemctl reboot --firmware-setup` restarts straight into it.

### Before you start

Know what you give up:

- Hibernation doesn't work while Secure Boot is on.
- Some older snapshots can't be restored.

Then check each of these:

- **Windows with BitLocker?** [Suspend BitLocker](#windows-and-bitlocker) before changing anything in your UEFI settings.
- **Up to date?** Run `omarchy update` and reboot if it asks you to.
- **TPM 2.0 and IOMMU on?** In your UEFI settings, turn on **TPM 2.0**, the security chip in your computer (often called Intel PTT or AMD fTPM), and **IOMMU**, which fences off what devices can reach in memory (Intel VT-d or AMD-Vi).
- **Can you clear the Secure Boot keys?** Your UEFI settings must let you. Some laptops, like many Razer Blades, don't, and can't use Secure Boot yet.
- **Still on Limine with an MBR disk?** Before Omarchy can switch to systemd-boot for Secure Boot, the disk holding your EFI system partition must use GPT. The switch stops before making changes if it finds MBR (`dos`).
- **Which bootloader?** Run `omarchy boot backend`. If it says `limine`, you have to use the menu rather than the steps below, because it first moves your computer to systemd-boot, the bootloader Secure Boot needs. That takes two reboots and can't be undone. The move deletes your older snapshots, and Windows may drop off the boot menu, so make sure your computer's own boot menu can start Windows before you begin.

### Turn on Secure Boot

1. Check whether your computer is ready.

   ```bash
   sudo omarchy boot secure --check
   ```

   If it prints nothing, you're ready. If it reports a problem, fix it (see [Troubleshooting](#troubleshooting)) and run the check again.

2. If you've already set up Omarchy Secure Boot and kept its keys, or you manage your keys with `sbctl`, skip to step 3. If you rely on other custom Secure Boot keys, stop here and check with whoever manages those keys. Changing them can stop another operating system from booting. Otherwise, reboot into your UEFI settings with `systemctl reboot --firmware-setup` and follow the steps for your firmware below to enter Setup Mode. Save your final changes and boot Omarchy.

3. Back in Omarchy, enroll the Secure Boot keys:

   ```bash
   sudo omarchy boot secure enable
   ```

   On the Snapdragon X2 HP OmniBook Ultra 14, reboot straight into UEFI settings with `systemctl reboot --firmware-setup` and set **Secure Boot** to **Enabled** before booting Omarchy. On the first boot immediately after **Clear All Secure Boot Keys**, HP firmware can wipe newly enrolled keys once (even when entering UEFI directly); if UEFI still shows **Platform Key: Not Enrolled**, exit without saving, re-enroll once more, then enable **Secure Boot** in UEFI. On other models, reboot normally.

4. Most computers switch Secure Boot on by themselves after this. If yours doesn't, turn it on in your UEFI settings. On ASUS boards, also set **OS Type** to **Windows UEFI Mode**.

   On MSI boards, if your UEFI settings have a **Secure Boot Preset** option, make sure it's set to **Maximum Security**, even if Secure Boot turned on automatically. Do this before resuming BitLocker if you suspended it. The **Hardware/OS Compatibility** preset can allow boot components that fail signature checks.

5. Check that it's working. Every line should say `PASS`:

   ```bash
   sudo omarchy boot secure status
   ```

6. If you suspended BitLocker, boot into Windows and [turn it back on](#windows-and-bitlocker).

### Clearing Secure Boot keys

Use the steps for your firmware to enter Setup Mode. On other brands, choose the option that clears **all** Secure Boot keys. Choose **Restore Factory Keys** only when those steps call for it. Avoid **Reset All Keys** and **Reset BIOS Defaults**. Menu names vary between models, so check your computer's manual if you can't find the option.

| Brand | Where to find it |
|---|---|
| **Dell / Alienware** | _Boot Configuration > Secure Boot > Expert Key Management_: enable **Custom Mode**, then **Delete All Keys**. Leave Custom Mode on. On models with an InsydeH2O _Security_ menu (such as the XPS 13 DX13260), set **Secure Boot** to **Enabled**, **Select Secure Mode** to **Audit Mode**, then under _Expert Key Management_ enable **Custom Mode** and set **Delete all Keys** to **YES**; accept any confirmation code shown on reboot. See [Troubleshooting](#troubleshooting). If the screen stays black at startup afterwards on a desktop with a graphics card, plug the monitor into the motherboard instead. |
| **Lenovo / ThinkPad** | _Security > Secure Boot_: **Clear All Secure Boot Keys**. On some models, **Reset to Setup Mode** doesn't clear them all. |
| **ASUS** | _Boot > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Clear Secure Boot Keys_. |
| **MSI** | _Settings > Security > Secure Boot_: set **Secure Boot Mode** to **Custom**, turn off **Provision Factory Default Keys**, then _Key Management > Delete All Secure Boot Variables_. |
| **Gigabyte / AORUS** | _Boot > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Reset to Setup Mode_. Answer no if it offers to **Reset without saving**. |
| **ASRock** | _Security > Secure Boot_: set **Secure Boot Mode** to **Custom**, then _Key Management > Clear Secure Boot Keys_. |
| **HP / OMEN** | _Security > Secure Boot Configuration_ (or _Boot Options_ on OmniBook): **Clear All Secure Boot Keys**, then confirm when you reboot. |
| **Framework** | _Security > Secure Boot > PK Options_: delete only the **Platform Key (PK)**. Leave **Enforce Secure Boot** as it is while deleting the PK. Avoid **Erase all Secure Boot Settings**, which can hide the Secure Boot state from Linux on affected firmware. If you already erased the keys, turn **Enforce Secure Boot** off, choose **Restore Secure Boot to Factory Settings**, then save and boot Omarchy once. Return to firmware to delete the PK and leave **Enforce Secure Boot** off until Omarchy enrolls its keys. After enrolling and rebooting, turn **Enforce Secure Boot** back on in UEFI if Secure Boot stays off. |

### Windows and BitLocker

BitLocker is Windows' disk encryption, and it can demand its recovery key when the boot setup changes. So if you also use Windows with BitLocker, suspend it while you set up Secure Boot. (Suspending is enough here. Installing Omarchy next to Windows is different: for that, BitLocker has to be [turned off completely](#bitlocker).)

First, save your 48-digit recovery key somewhere other than this computer. Then, before changing any UEFI settings, open a terminal as administrator in Windows and run:

```powershell
manage-bde -protectors -disable C: -RebootCount 0
```

When you're ready to turn BitLocker back on, start Windows from your computer's own boot menu and run this in an administrator terminal.

```powershell
manage-bde -protectors -enable C:
```

### Turn off Secure Boot

1. If you use Windows with BitLocker, [suspend it](#windows-and-bitlocker) first.
2. Reboot into your UEFI settings with `systemctl reboot --firmware-setup` and set **Secure Boot** to **Disabled**.
3. Back in Omarchy, run:

   ```bash
   sudo omarchy boot secure disable
   ```

4. If you suspended BitLocker, boot into Windows and [turn it back on](#windows-and-bitlocker).

### Troubleshooting

| Problem | Fix |
|---|---|
| The check mentions DKMS modules | DKMS modules are drivers your computer built itself, and Secure Boot can't load those. Remove the `-dkms` package it names and its leftover folder in `/var/lib/dkms`, or replace it with Omarchy's signed version, such as `linux-omarchy-nvidia-open` for `nvidia-open-dkms`. For Xbox controllers, run `omarchy install gaming xbox-controllers`. Signed drivers need `linux-omarchy` to be your only kernel, and not held back from updates. |
| TPM 2.0 is missing | Turn on **TPM 2.0** (Intel PTT or AMD fTPM) in your UEFI settings. If there's a PCR bank setting, choose **SHA-256**. |
| IOMMU is unavailable | Turn on **Intel VT-d** or **AMD-Vi** in your UEFI settings. |
| `iommu.passthrough=0 missing or overridden` | Run `sudo omarchy boot rebuild` and reboot. |
| An `immutable` key error during enrollment | An existing firmware key may be blocking enrollment. If you're setting up with new keys, follow the [instructions for your firmware](#clearing-secure-boot-keys) to enter Setup Mode. |
| Setup keeps asking you to clear the keys, or the UEFI offers only **Audit Mode** | On affected Dell firmware, clear all Secure Boot keys and select **Audit Mode** in UEFI. On XPS 13 DX13260 InsydeH2O firmware (_Security_ tab), set **Secure Boot** to **Enabled**, **Select Secure Mode** to **Audit Mode**, then under _Expert Key Management_ set **Custom Mode** to **Enabled** and **Delete all Keys** to **YES**, and accept the confirmation code shown on reboot. Secure Boot enforcement stays off while the firmware is in Audit Mode. Boot Omarchy and open _Setup > Security > Secure Boot_. Choose **Re-enroll Secure Boot keys** if offered, then confirm **Enable Secure Boot now?** and follow the wizard's reboot instructions. |
| `SecureBoot=0` after rebooting | Turn on **Secure Boot** in your UEFI settings. On ASUS boards, also set **OS Type** to **Windows UEFI Mode**. |
| An `extra signature` error | Another tool, such as `sbctl sign`, re-signed Omarchy's boot files. Run `sudo omarchy boot secure status` and use `sudo sbctl remove-file <path>` for each path listed on the `sbctl tracking` line. If the error names the kernel, reinstall it with `sudo pacman -S linux-omarchy`. If it names the loader, run `sudo pacman -S systemd-boot-omarchy-signed`. Then run `sudo omarchy boot rebuild`. Don't use `sbctl sign` on Omarchy's files. |
| Factory reset or snapshot restore refuses to run | [Turn off Secure Boot](#turn-off-secure-boot) first. |

# Chapter 50: Troubleshooting

This chapter is for when something is broken. Find your symptom below. For "how do I..." questions, see [the FAQ](#chapter-51-faq).

If your problem isn't here, run `omarchy debug` in a terminal. Choose _Upload log_ and share the link in #omarchy-help on [Discord](https://omarchy.org/discord). If you're offline, choose _Save in current directory_ and share the log when you're back online.

## Installing and starting up

### The USB stick won't boot

Turn off **Secure Boot** in your UEFI settings (the firmware setup screen, also called the BIOS) before booting the stick, but leave **TPM 2.0** on. The installer can't start with Secure Boot on. You [set Secure Boot up](#secure-boot) again once Omarchy is installed. See [Installing Omarchy](#chapter-2-installing-omarchy).

### I can't type the disk password at startup

You're probably on a Bluetooth keyboard. The disk password can't be entered from one at startup, just like you can't use a Bluetooth keyboard to enter the BIOS on a PC. Use a keyboard with a cable or a 2.4GHz dongle. See [Installing Omarchy](#chapter-2-installing-omarchy).

### Windows is gone from the boot menu

Run `omarchy boot backend` to see which bootloader you have. With `systemd-boot`, hold `Space` while the computer starts to show the menu, and if Windows isn't listed, pick Windows Boot Manager from your computer's own boot menu instead. With `limine`, run `limine-scan` to add Windows. See [dual boot](#choosing-your-os-at-boot).

### Windows asks for a BitLocker recovery key

That happens when Windows with BitLocker is started from Omarchy's boot menu. Start it from your computer's own boot menu instead. See [dual boot](#turning-bitlocker-back-on).

### Secure Boot setup fails or reports an error

See the [Secure Boot troubleshooting table](#troubleshooting).

## Updates

### An update broke my system

Roll back to the snapshot taken just before the update: see [system snapshots](#chapter-48-system-snapshots). If that doesn't fix it, run `omarchy debug`, choose _Upload log_, and share the link in #omarchy-help on [Discord](https://omarchy.org/discord). As a last resort, `omarchy reinstall` puts back every default package and config, and overwrites your own config changes. See [resetting to the defaults](#resetting-to-the-defaults).

## Logging in

### My password is rejected at login or sudo

You probably typed it wrong ten times and got locked out. The lockout clears on its own after two minutes.

If you have another administrator account, press `Ctrl + Alt + F2` to sign in to it at a text console and run `sudo faillock --reset --user <your-username>`. Otherwise, wait for the lockout to clear before trying again.

### My password is accepted, but I return to the login screen

A broken session environment file can prevent the desktop from starting even when your password is correct. This is especially worth checking after editing `~/.config/uwsm/env.d/`.

Press `Ctrl + Alt + F2`, log in with your normal username and password, and inspect the current boot's user journal:

```bash
journalctl -b -t omarchy-session --no-pager
journalctl --user -b -u omarchy-hyprland.service --no-pager
```

Look for an error naming one of your environment files and move that file out of `env.d` before trying to log in again. For example, if the error names `99-custom`:

```bash
mkdir -p ~/.config/uwsm/disabled
mv -i ~/.config/uwsm/env.d/99-custom ~/.config/uwsm/disabled/
```

A fatal error while an override runs can prevent the desktop from starting. A system snapshot rollback leaves these files in `/home` as they are.

Once you can log in, fix the saved copy before moving it back. `bash -n` catches syntax errors without running the file. Keep a working terminal open while testing changes.

### The desktop won't start, or the machine has too little memory for it

Tiny is Omarchy with everything but the window manager taken away. You get Hyprland with your hotkeys and real windows, a small status bar with the workspaces, clock, and battery, and a small launcher on `Super + Space` that opens apps and reboots or shuts down. The top bar, panels, notifications, and animations stay off.

You'd want it in two cases: as a way back in when the full desktop won't come up, or to run a machine with very little memory (a 2 GB laptop, a Raspberry Pi) or one that should give all its memory to one job, like a local model.

To get in for one boot, when the desktop is broken:

1. Bring up the boot menu as the computer starts. On systemd-boot, hold `Space`. On Limine, press any key as soon as it appears. (`omarchy boot backend` told you which one you have, back when things worked; if you don't know, try both.)
2. On systemd-boot, pick _Tiny Omarchy_. On Limine, press `e` on the Omarchy entry and add `omarchy.tiny` to the end of the kernel command line.
3. Log in, open a terminal, and fix what's broken. The next boot is the full desktop again.

To stay in Tiny until you say otherwise:

1. Open the System menu (`Super + Escape`), hold `Ctrl`, and _Reboot_ turns into _Reboot into Tiny_. Or run `omarchy system tiny on`.
2. To come back, run `omarchy system tiny off`, which reboots into the full desktop.

`omarchy system tiny status` tells you which one you're in and which one the next boot will be.

A few things work differently in Tiny, because the parts that normally do them aren't running:

- Locking with `Super + Ctrl + L`, closing the lid, or suspending signs you out to the login screen. Nothing locks when the machine sits idle, but on a laptop the screen turns off after ten minutes without typing or moving the pointer (scrolling, clicking or touching alone doesn't count), and any key turns it back on. Videos and games keep it on.
- There are no notifications.
- Wi-Fi and Bluetooth are set up from the terminal: `nmtui` for Wi-Fi, and `omarchy bluetooth start` to turn Bluetooth on before you use `omarchy bluetooth`.
- Anything that would pop up a password prompt needs `sudo` in a terminal instead.
- Themes are changed with `omarchy theme set`.

## Keyboard and display

### All my Super hotkeys stopped working

On some ASUS ROG and TUF laptops, `Fn + Super` is an easy-to-miss chord that toggles a firmware Windows-key lock (meant for gaming so you don't leave a game by accident). Nothing on screen tells you it happened. While the lock is on, Super emits nothing at all, so every Omarchy hotkey that uses Super just stops, and it looks like Hyprland broke.

Press `Fn + Super` once before you dig into `~/.config/hypr/`, and if that doesn't bring Super back, press it again so you don't leave the lock on. This is not Fn-lock, which only changes what the F-key row does.

### Some apps are too large or too small on my display

GTK and X11 apps share one scale across all displays. With several screens connected, apps can look small on the denser one. If apps are oversized, check for a `GDK_SCALE` override in `~/.config/hypr/monitors.lua`. Pick a scale for your display in the display panel (`Super + Ctrl + D`) and restart the affected apps. See [monitors](#when-some-apps-come-out-oversized).

For Spotify, you can use `Ctrl + Minus` to shrink the UI (and `Ctrl + Plus` to make it bigger).

## Hardware

### Is all my hardware working?

Run `omarchy rollcall` in a terminal. It checks the things that tend to go missing on new or unusual hardware, and says pass, fail, or skip for each, with the reason:

| Check | Passes when |
| --- | --- |
| `wifi` | The Wi-Fi adapter has a driver and NetworkManager can use it |
| `bluetooth` | The Bluetooth controller has a driver and is powered |
| `audio-output` | Speakers or headphones reach the sound system |
| `audio-input` | The built-in microphone does too (laptops) |
| `panel` | The built-in screen is connected (laptops) |
| `backlight` | The built-in screen's brightness can be set (laptops) |
| `touchpad` | The built-in touchpad is detected (laptops) |
| `graphics` | The desktop is drawn by the GPU, not the CPU |
| `battery` | Battery charge and health can be read |
| `services` | No system service has failed |

Hardware your machine doesn't have is skipped, and so is a radio you turned off yourself. Hardware that's there without a working driver is a failure.

Name the checks to run only some, like `omarchy rollcall wifi bluetooth`. It changes nothing and needs no password.

The report leaves out anything personal, like network names, serial numbers, and your username, so you can paste it straight into a [GitHub issue](https://github.com/omacom/omarchy/issues) or #omarchy-help on Discord.

### Wi-Fi, Bluetooth, audio, or the trackpad just stopped working

Before you reboot, try restarting the offending piece on its own. _Update > Hardware_ in the Omarchy menu (`Super + Space`) has Wi-Fi, Bluetooth, Audio, and Trackpad, and reloading one of those clears up the majority of "it worked five minutes ago" situations: a Bluetooth headset that won't reconnect, a trackpad that went dead after a suspend, sound that vanished when you unplugged a monitor.

### My external speakers aren't playing

Probably because they're not set as the primary output. Click the speaker icon on the right side of the top bar, and it opens the volume panel where you can pick the output device (and mix per-app volumes too).

### My laptop speakers sound off

On some laptops, Omarchy automatically applies a speaker tuning that corrects the built-in speakers' frequency response. `omarchy audio tuning status` tells you whether one is active on your machine, and `omarchy audio tuning off` turns it off if you'd rather hear the speakers raw.

### Suspend or hibernation doesn't work reliably

Not all hardware sleeps well. You can hide suspend with `omarchy toggle suspend` and remove hibernation with `omarchy hibernation remove`. See [power, sleep and hibernation](#chapter-37-power-sleep--hibernation).

### The camera on my Intel Mac doesn't show up

Its firmware is downloaded once the Mac has been online. See [the FaceTime HD camera](#the-facetime-hd-camera).

## Apps

### 1Password's authorization prompts for the SSH agent or CLI don't appear

There are two possible reasons:

1. Hardware acceleration is off. For the rich approval prompt to appear, _Settings > Advanced > Use Hardware Acceleration_ must be turned on in 1Password. This requires a reboot to begin working.
2. You haven't launched 1Password since booting up. Start it, and the prompts appear.

# Chapter 51: FAQ

Short answers to the questions people ask in their first weeks, with a link to the chapter that has the full story. If something is broken rather than unknown, see [Troubleshooting](#chapter-50-troubleshooting).

## First day

### How do I open the menu or start an app?

Press `Super + Space`. That opens the Omarchy menu, which is also the app launcher: start typing the name of an app and hit `Enter`. `Super + Alt + Space` shows every app as a grid. See [windows and workspaces](#chapter-8-windows--workspaces).

### How do I close a window?

`Super + W`. See [windows and workspaces](#chapter-8-windows--workspaces) for moving, resizing, and the rest.

### How do I see all the hotkeys?

`Super + K` shows all the main ones on screen. See [hotkeys](#chapter-10-hotkeys) for the full reference.

### How do I install an app?

Pick _Install > Package_ in the Omarchy menu and type its name. If it isn't there, try _Install > AUR_. See [installing and removing software](#chapter-17-installing-and-removing-software).

### How do I get rid of all the extra software?

If you don't want programs like Obsidian or LibreOffice or any of the other preinstalled stuff, you can very easily remove it:

- **One package at a time:** run _Remove > Package_ to see every package that's installed. Select any you'd like to remove with `Tab`, then remove everything you've selected with `Return`.
- **Web apps:** use _Remove > Web App_ to remove any of the preinstalled web apps you don't want.
- **Everything at once:** run _Remove > Preinstalls_ to sweep out all the preinstalled extras (web apps, TUIs, and optional applications) in one go. The hotkeys that launched them go away with them, so you're left with a clean slate of bindings to fill with your own under _Setup > Keyboard > Keybindings_.

### How do I undo an update that went wrong?

Boot back into the snapshot Omarchy took before the update. See [system snapshots](#chapter-48-system-snapshots).

### How do I change my password?

_Update > Password_ in the Omarchy menu changes your login password and the disk password together. See [security](#changing-your-passwords).

### How do I run Omarchy next to Windows?

See [dual boot with Windows](#chapter-4-dual-boot-with-windows). To run Windows inside Omarchy instead, see [Windows VM](#chapter-24-windows-vm).

## Keyboard, clock, and region

### How do I switch between keyboard layouts?

Pick the layouts you want under _Setup > Keyboard > Layouts_ in the Omarchy menu, then press `Super + I` to cycle through them, and `Super + Shift + I` to go back. The top bar shows your current layout once you have more than one, and you can click it to switch too. See [Keyboard, Mouse, Trackpad](#chapter-35-keyboard-mouse-trackpad).

### How do I change the clock format to 12-hour?

Right-click the clock in the top bar to cycle through the common formats, including the 12-hour ones. You can also set the format directly:

```
omarchy bar set omarchy.clock format "dddd h:mm AP"
```

This will display Sunday 10:55 AM.

### How do I change my timezone?

Run _Setup > Region > Timezone_ in the Omarchy menu and pick from the list. When you travel, Omarchy notices that the local time is different and offers to switch. If the timezone is right but the clock itself has drifted, _Update > Time_ restarts the time synchronization for you.

## Network and disks

### How do I change my DNS, share my Wi-Fi, or check my connection speed?

DNS is under _Setup > Network > DNS_, _Setup > Network > QR Code_ shows a code a phone can scan to join your Wi-Fi, and _Trigger > Speed Test > Network_ measures your connection. See [networking](#chapter-36-networking).

### How do I check how fast my disk is?

_Trigger > Speed Test > Disk_ measures live read and write speed on your drive, or `omarchy disk speedtest` from the terminal.

## Printers and displays

### How do I add a printer?

Printing is set up and running out of the box, but printers on the network don't appear on their own, so you add each one yourself:

1. Open _Print Settings_ from the apps grid (`Super + Alt + Space`).
2. Choose _Add_, and give it a moment to look. A printer plugged in over USB, and most network printers, are found for you.
3. If yours isn't in the list, pick _Network Printer > Internet Printing Protocol (ipp)_ and enter its address. The printer's own display or its web page will tell you what that is, usually something like `192.168.1.50` with a queue of `ipp/print`.
4. Choose _Forward_ and pick a driver. A modern printer works best on the driverless _IPP Everywhere_ profile, and an older one wants the model's own driver.

Right-click a printer and choose _Set as Default_ to pick which one your apps reach for first, and _Properties_ to set paper size, duplex and quality.

Printing to a PDF file works without any printer at all.

### How do I get the speakers + webcam working on my Apple Studio Display?

You'd think that it should all work just plugging in USB-C, but unfortunately that isn't the case. The solution I've found to make it work reliably is using [the WJESOG DisplayPort + USB-A => USB-C cable](https://www.amazon.com/WJESOG-DisplayPort-Adapter-Converter-Thunderbolt/dp/B0BNX7MS6N/). Then speakers and webcam work like a charm.

Brightness control for Apple displays (both Studio and XDR) is built in, on the regular keyboard brightness keys. See [monitors](#apple-displays).

## Files

### How do I change where screenshots or screenrecordings are saved?

Saved screenshots go to `~/Pictures/Screenshots` by default. To use another directory, add this to a file under `~/.config/uwsm/env.d/` (like `~/.config/uwsm/env.d/capture`):

```
export OMASNAP_SCREENSHOT_DIR="$HOME/Pictures/Captures"
```

You can do the same for screenrecordings using `OMARCHY_SCREENRECORD_DIR`.

Omasnap, the screenshot tool, creates its screenshot directory automatically. Create the screenrecording directory yourself, then restart Omarchy for either change to take effect.
