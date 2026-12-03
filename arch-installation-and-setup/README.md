# Arch Linux - Developer Laptop Setup Guide

> A step by step guide to install and setup **Arch Linux** for development on your laptop.  

Installing Arch Linux, while not necessary can be a very good learning experience and help you understand a lot about how the system works. Which packages are necessary to run certain services and so on. 

While it is hard, if you approach it with a learning mindset can be very fun and will help you become very fluent in the language of the almighty terminal.

>[!WARNING]
>I suggest you approach this with a learning mindset as you'll regret it dearly otherwise.
>Also, things don't break as often, as long as you keep everything organized. 

>[!NOTE]
>Reference links to official documentation and video tutorials will be included throughout the guide.
>Also, this is mostly for Windows users only. idk about mac, deal with it.

---

## Table of Contents

- [What We're Building](#what-were-building)
- [Pre-Install Prep](#pre-install-prep)
- [Installation](#installation)
- [Archinstall](#archinstall)
- [Post Installation Setup](#post-installation-setup)
- [Package Reference](#package-reference)

## What We're Building

The goal is to get a working Arch Linux installation ready for everyday use and development. 

 **What this covers**

- Preparing your laptop for installation.
- Creating a bootable Arch Linux USB.
- Installing Arch Linux using archinstall.
- Setting up your Desktop environment.
- Configuring essential system utilities.
- Installing development tools.
- Basic system maintenance.

**What you'll need**

- A laptop or desktop.
- A USB drive (8GB or larger).
- An Internet connection. 
- Free disk space.
- A lot of patience. 


>[!NOTE]
>While you can use as much storage as you want, I personally recommend allocating 90GB or a little bit more at first since you'll be experimenting and learning with different packages and tools.
> 60 - 70 GB is perfectly fine too!. 

---

## Pre-Install Prep 

Before installing anything, we'll prepare the necessary files and make sure everything is ready.

>Make sure the iso image you install is named `archlinux-x86_64.iso` and not others.


| Tool              | Purpose               | Link         |
|-------------------|-----------------------|--------------|
| Arch Linux ISO    | Installation image    | [Download](https://archlinux.org/download/) |
| Rufus (windows)   | Create Bootable USB   | [Download](https://rufus.ie/en/) |


*Installing ISO* - From the link, scroll down until you find **Worldwide** and click on the first link (fast download)

**Creating Bootable Drive**

* Install Rufus.
* Plug-in the Pendrive.
* Select the ISO image and click start with default options.
<img src='./assets/Rufus.png' />


**Creating download partition**
You can skip this part if you already know how to create partitions/ allocate memory.

We'll be creating some unallocated space on your existing Windows drive for Arch Linux installation later.

* Right click on your start menu and select **disk management**.
<img src='./assets/StartMenu.png' />

* Locate the disk containing your Windows installation.
<img src='./assets/DiskMgmt.png' />

* Find your partition (usually C:), right-click it and select **Shrink Volume**.
<img src='./assets/ShrinkVolume.png' />

* Wait for Windows to calculate the available shrink space.
* Under `Enter the amount of space to shrink in MB`, enter the amount of storage you want to allocate to Arch Linux. (eg: 92160 will free approx. 90GiB of memory)
<img src='./assets/AllocateSpace.png' />

* Leave it Unallocated and exit. 

>[!WARNING]
>Make sure you enter the amount of space you want to SHRINK, not the amount of space you want to keep.
>YouTube tutorial [here](https://www.youtube.com/watch?v=pJQ-bm3SY7s).


**Before Proceeding**
- Back up important files. 
- Verify the downloaded ISO.
- Make sure your bootable USB is ready.
- Verify Partitions
- Verify your device key to enter BIOS. 

---

## Installation 

We'll be using `archinstall`, the guided installer included with the official Arch Linux installation image.
It makes the initial installation considerably easier without needing you to manually configure every component.

>Trust me, You do NOT want to do it manually, but if you're Interested then click [here](https://wiki.archlinux.org/title/Installation_guide) for the docs and [here](https://www.youtube.com/watch?v=TS1ghG3c3xI) for the tutorial.
>It'll help you understand a lot if you do it manually btw and tutorials make it significantly easier.

**Starting** : This part is universal and won't change even for manual installation.

* Shutdown your laptop/pc.
* Plug in your USB bootable.
* Turn on your pc and enter into BIOS. (IMPORTANT)
* Don't touch anything else, just navigate to boot options and turn off **Secure Boot**.
* Change the boot order to boot into the USB drive first. Then save and exit.
* Select the first option to enter into the installer.
<img src='./assets/Firstmenu.png' />

*  Let it load until you enter the fakeroot environment.
<img src='./assets/root.png' />

* Connect to wifi (necessary if you're on wireless connection)

- enter into iwd an interactive prompt for network connection
```bash
iwctl
```

- list the available device

```bash
device list
```

it'll show something like eg:


| Name             | Address          | Powered          | Adapter       | Mode      |
|------------------|------------------|------------------|---------------|-----------|
| wlan0            |8c:70:5a:21:cc:a4 | on               | phy0          | station   |


- connect with the device where SSID is your wifi name 

```bash
station name connect SSID
```

eg: station wlan0 connect worldlinkwifi 

- enter your wifi password then exit iwd

```bash
exit
```

* Ping a webserver to check if connected to wifi successfully
```
ping google.com
```

---

## Archinstall
You can find the docs for archinstall process [here](https://computingforgeeks.com/install-arch-linux-archinstall/)


* After successfully connecting to the internet,  
```bash
archinstall
```


Wait until the download interface loads.

<img src='./assets/ArchInstall.png' />

Here, most things are turned on by default so we'll only change a few things.

* Navigate to `Disk configuration` menu, enter it to partition your disk (make sure you know which partition is the one we unallocated earlier).

<img src='./assets/disk.png' />
<img src='./assets/part.png' />


- select `best-effort` partition layout

<img src='./assets/diskconf.png' />

- Find the 90GiB partition we created earlier from the list. (the Image below is just an example of how the menu will look like.)

<img src='./assets/Disklist.png' />

- Select the `ext4` format (recommended) and select 'No' for separate partition for /home.



>[!WARNING]
>Make sure the disk you selected is REALLY the one unallocated partition you created. 
>After you confirm and proceed with creating the partition then the partition will be wiped.



* You can leave it as is, or select a boot loader that you're comfortable with.
<img src='./assets/Boot.png' />

* Similarly, set `Root password` and `User account` make sure to allow your user to be (sudo).
* Now, For `Profile` i suggest you do a little bit of research on it, but i recommend you select KDE as your first, inside Desktop. 


>[!NOTE]
>To help you choose a bit at first I'll briefly introduce you to the ones I recommend.
>
>Cinnamon - easiest transition from Windows. (I haven't used this so I don't really know about it.)
>KDE Plasma - best for Windows feel with customization options. (Recommended for beginners)
>Xfce - very lightweight and fast.
>GNOME - Very easy to use, feels like a TABLET system in my opinion.
>Hyprland - Beautiful animations and Very nice ricing community. (What I personally use)
>i3 - neat and minimal, consider it if you want to seriously learn keyboard-based linux.



<img src='./assets/Profile.png' />
<img src='./assets/ProfileList.png' />
<img src='./assets/Desktop.png' />

- You can leave the graphic driver and greeter options as default or you can choose based on what you need.

* For Audio, I recommend going with `pipewire` as it supports everything.
* For Network configuration, select `Use NetworkManager` (necessary for GNOME or KDE) or `Copy ISO network configuration in installation` (this will keep your network config from earlier.)
* For Timezone, enter it and press `/` to quick search. Search for *Kathmandu* and press enter.
* Navigate to Install and proceed until your install starts.
* Wait for your install to finish.
* After the install finishes, it'll ask if you want to chroot / post installation config or reboot or shutdown. 
* Select reboot or shutdown, whichever feels more comfortable for you to remove the bootable USB before your device turns back on.

---

## Post Installation Setup 

>[!NOTE]
>You might have to reconnect to the wifi after you login into your system for the first time.
>If you want to know what each package does, just search it up, no seriously. 
>You'll learn. 



For post installation setup, We'll install necessary packages for development and some fonts so you don't have to stare at weird boxes for languages that are not english.

Update your system. It is a good practice to update your system every once in a while. You also have to clean up your system every once in a while to free up space and remove orphaned and residue packages 

```bash
sudo pacman -Syu
```

Install whichever browser you use

```bash
sudo pacman -S firefox chromium
```

```bash
yay -S brave
```

Install development tools and fonts

```bash
sudo pacman -S --needed git nano vim neovim code base-devel jdk-openjdk python cmake make gcc fish noto-fonts noto-fonts-cjk noto-fonts-extra fzf wget curl openssh docker docker-compose npm nodejs python-pip ninja xdg-user-dirs xdg-utils
```

Install AUR (yay), It is necessary as it allows you to install packages not available on the official arch package repository.

```bash
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

Some useful applications.
```bash
sudo pacman -S --needed mousepad usbutils dosfstools less tree zip unzip p7zip lsof ntfs-3g udisks2 mpv ffmpeg imagemagick vlc uwsm ufw pacman-contrib pipewire-alsa pipewire-pulse wireplumber clamav flameshot
```

Starting services and such.
```bash
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
sudo systemctl enable --now ufw
sudo ufw enable
xdg-user-dirs-update #creates folders such as Downloads, Pictures, Videos etc. if not already made 
```

Setup your Git
```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Useful terminal commands
```bash
pwd       # Show current directory
ls -la    # List all files, including hidden ones
cd ..     # Move one directory back
cd ~      # Go to your home directory
mkdir     # Create a directory
touch     # Create an empty file
cp        # Copy files
mv        # Move or rename files
rm        # Remove files
```

Do this every once in a while to remove / clean your pacman cache
```bash
paccache -vrk2    #leaves newest 2 versions of a package and removes older ones
paccache -ruk0    #clears all uninstalled packages
```


>[!NOTE]
>I know that setting up your linux pc can be a long and time consuming process and I also know that you will suffer a lot of errors along the way. Yes, Even if you're following this guide. It's kinda unavoidable but I promise, as long as you follow the guide properly and do some research of your own you will go through it all without much trouble.
> 
>Just be Patient with yourself. Search what you don't understand. You'll get there eventually.
>The initial setup is just a one time process and then you can manage as you go and it'll be just fine.

---

## Package Reference

This section briefly explains what each package does and why it's included in the installation. You don't necessarily need every package listed here. Feel free to skip the ones you don't need.

### 1. Development Tools and Programming Languages

| Package           | Purpose                                                                               |
|-------------------|---------------------------------------------------------------------------------------|
| `git`             | Version control system for tracking changes in code and collaborating on projects.    |
| `nano`            | Simple, beginner-friendly terminal text editor.                                       |
| `vim`             | Powerful keyboard-based terminal text editor.                                         |
| `neovim`          | Modern, extensible version of Vim.                                                    |
| `code`            | Visual Studio Code editor (package variant depends on the configured repositories).   |
| `base-devel`      | Essential tools required for building packages, especially AUR packages.              |
| `jdk-openjdk`     | OpenJDK development kit for Java development.                                         |
| `python`          | Python programming language interpreter.                                              |
| `python-pip`      | Package installer for Python packages.                                                |
| `gcc`             | GNU compiler collection, commonly used for compiling C and C++ programs.              |
| `cmake`           | Build system generator used by many C/C++ projects.                                   |
| `make`            | Build automation tool.                                                                |
| `ninja`           | Fast build system, often used alongside CMake.                                        |
| `nodejs`          | JavaScript runtime built on Chrome's V8 engine.                                       |
| `npm`             | Package manager for Node.js.                                                          |
| `docker`          | Platform for running applications inside containers.                                  |
| `docker-compose`  | Tool for defining and managing multi-container Docker applications.                   |

### 2. Terminal Utilities and Networking

| Package           | Purpose                                                                                       |
|-------------------|-----------------------------------------------------------------------------------------------|
| `fish`            | User-friendly alternative shell with autosuggestions and syntax highlighting.                 |
| `fzf`             | Command-line fuzzy finder for searching files, commands, and other input.                     |
| `wget`            | Utility for downloading files from the internet.                                              |
| `curl`            | Command-line tool for transferring data using various network protocols.                      |
| `openssh`         | Tools for secure remote connections and SSH-based authentication.                             |
| `less`            | Terminal pager for viewing long text files.                                                   |
| `tree`            | Displays directory structures in a tree-like format.                                          |
| `lsof`            | Lists open files and the processes using them.                                                |
| `usbutils`        | Utilities for inspecting USB devices, including `lsusb`.                                      |
| `dosfstools`      | Utilities for creating and checking FAT filesystems.                                          |
| `xdg-user-dirs`   | Manages standard user directories such as Downloads, Documents, and Pictures.                 |
| `xdg-utils`       | Utilities for interacting with desktop environment features, such as opening URLs and files.  |

### 3. Fonts

| Package               | Purpose                                                               |
|-----------------------|-----------------------------------------------------------------------|
| `noto-fonts`          | General-purpose fonts covering a wide range of languages and scripts. |
| `noto-fonts-cjk`      | Fonts for Chinese, Japanese, and Korean characters.                   |
| `noto-fonts-extra`    | Additional Noto font families and styles.                             |

### 4. General-Purpose Applications and Utilities

| Package           | Purpose                                                                           |
|-------------------|-----------------------------------------------------------------------------------|
| `mousepad`        | Lightweight graphical text editor. It's like notepad                              |
| `zip`             | Utility for creating ZIP archives.                                                |
| `unzip`           | Extracts ZIP archives.                                                            |
| `p7zip`           | Utilities for handling 7z and other archive formats.                              |
| `ntfs-3g`         | Allows Linux to read and write NTFS filesystems.                                  |
| `udisks2`         | Provides disk and storage device management services.                             |
| `mpv`             | Lightweight multimedia player.                                                    |
| `vlc`             | Multimedia player supporting a wide range of audio and video formats.             |
| `ffmpeg`          | Framework for processing, converting, recording, and streaming audio and video.   |
| `imagemagick`     | Tools for editing, converting, and manipulating images.                           |
| `flameshot`       | Screenshot utility with built-in annotation tools.                                |
| `pacman-contrib`  | Additional utilities for Pacman, including `paccache` for package cache cleanup.  |

### 5. System Services, Audio and Security

| Package           | Purpose                                                                       |
|-------------------|-------------------------------------------------------------------------------|
| `pipewire-alsa`   | Provides ALSA compatibility through PipeWire.                                 |
| `pipewire-pulse`  | Provides PulseAudio compatibility through PipeWire.                           |
| `wireplumber`     | Session and policy manager for PipeWire.                                      |
| `ufw`             | Uncomplicated Firewall, a frontend for managing firewall rules.               |
| `clamav`          | Open-source antivirus toolkit for scanning files for malware.                 |
| `uwsm`            | Universal Wayland Session Manager, used to manage Wayland desktop sessions.   |

### 6. AUR Helper

| Package   | Purpose                                                                                                   |
|-----------|-----------------------------------------------------------------------------------------------------------|
| `yay`     | AUR helper that simplifies searching, installing, and updating packages from the Arch User Repository.    |



> [!NOTE]
> Some packages are optional and may not be necessary for everyone. Install only what you need.
>
> AUR packages are community-maintained and are not officially supported by Arch Linux. Always review their build files before installing.


---

>*P.S.* Don't curse me during the process if I managed to sway you into installing arch btw.
>Peace!
