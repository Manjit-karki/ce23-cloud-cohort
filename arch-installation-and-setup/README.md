# Arch Linux - Developer Laptop Setup Guide (Arch flavour)

> A step by step guide to install and setup **Arch Linux** for development on your laptop.  

Installing Arch Linux, while not necessary can be a very good learning experience and help you understand a lot about how the system works. Which packages are necessary to run certain services and so on. 

While it is hard, if you approach it with a learning mindset can be very fun and will help you become very fluent in the language of the all mighty terminals.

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
- [Installation (Arch-Install)](#installation)
- [Post Installation Setup](#post-installation-setup)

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

1. Install Rufus.
2. Plug-in the Pendrive.
3. Select the ISO image and click start with default options.
<img src='./assets/Rufus.png' />


**Creating download partition**
You can skip this part if you already know how to create partitions/ allocate memory.

We'll be creating some unallocated space on your existing Windows drive for Arch Linux installation later.

1. Right click on your start menu and select **disk management**.
<img src='./assets/StartMenu.png' />

3. Locate the disk containing your Windows installation.
<img src='./assets/DiskMgmt.png' />

4. Find your partition (usually C:), right-click it and select **Shrink Volume**.
<img src='./assets/ShrinkVolume.png' />

6. Wait for Windows to calculate the available shrink space.
7. Under `Enter the amount of space to shrink in MB`, enter the amount of storage you want to allocate to Arch Linux. (eg: 92160 will free approx. 90GiB of memory)
<img src='./assets/AllocateSpace.png' />

8. Leave it Unallocated and exit. 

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

**Starting** 
This part is universal and won't change.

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
    ```iwctl```

    - list the available device
    ```device list```
    it'll show somethng like eg:

| Name             | Address          | Powered          | Adapter       | Mode      |
|------------------|------------------|------------------|---------------|-----------|
| wlan0            |8c:70:5a:21:cc:a4 | on               | phy0          | station   |

 - connect with the device where SSID is your wifi name 

    ```station name connect SSID```
    eg: station wlan0 connect worldlinkwifi 

 - enter password
    exit iwctl 
    ```exit``` 

* Ping a webserver to check if connected to wifi successfully
  ```ping google.com```


**Installation Walkthrough (archinstall)**

After you are successfully connected to the internet/wifi.

```archinstall```
  


---

## Post Installation Setup 

