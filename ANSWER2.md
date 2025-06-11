# TASK 2

---

## 1. Create a Virtual Machine and Install Fedora with LVM

#### 1. Downloaded Fedora Server ISO

#### 2. Setup Virtual Machine

The iso image is attached andS resources are allocated to the virtual machine

![Alt Text](/materials/que2/Step1-%20FedoraIsoImage.png)

![Alt Text](/materials/que2/Step2%20-%20Processor%20Configuration.png)

![Alt Text](/materials/que2/Step3%20-%20Memory.png)

![Alt Text](/materials/que2/Step4%20-%20Network%20Type.png)

![Alt Text](/materials/que2/Step5%20-%20DiskType.png)

![Alt Text](/materials/que2/Step6-%20Disk%20Capacity.png)

---

## 2. Install Fedora

Fedora installer was booted while starting the VM

![Alt Text](/materials/que2/Step7%20-%20InstallationGuide.png)

The installation destination is customized to configure LVM

![Alt Text](/materials/que2/Step8.png)

The mount points are created automatically and LVM is mounted on the root

![Alt Text](/materials/que2/Step9.png)
![Alt Text](/materials/que2/Step10.png)

The root password is set

![Alt Text](/materials/que2/Step11.png)

The fedora installation and setup is complete with LVM

![Alt Text](/materials/que2/Step12.png)

## 3. Add Another Disk Drive and Extend Root Partition

THe commands df -h and lsblk are checked to see the existing disk and their size.

![Alt Text](/materials/que2/Step13.png)
![Alt Text](/materials/que2/Step14.png)

Virtual Hard Disk is added to the virtual machine after shutting down the VM.

![Alt Text](/materials/que2/Step15.png)
![Alt Text](/materials/que2/Step16.png)

The lsblk command is used to identify the new disk

![Alt Text](/materials/que2/Step17.png)

The new disk is configured as a Physical volume

![Alt Text](/materials/que2/Step18.png)

The volume group is extended from the new disk

![Alt Text](/materials/que2/Step19.png)

The root's logical volume is extended by 5GB

![Alt Text](/materials/que2/Step20.png)

The filesystem of the root is also resized to the new space

![Alt Text](/materials/que2/Step21.png)

The new size of the root partition is checked

![Alt Text](/materials/que2/Step22.png)

---
