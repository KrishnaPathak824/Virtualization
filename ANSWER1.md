# TASK 1

---

## 1. Install a Type 2 Hypervisor

**Downloaded and Installed VMWare Workstation**

![Alt Text](/materials/que1/VMware%20Installation.png)

---

## 2. Create a Virtual Machine for Proxmox VE

#### 1. Downloaded Proxmox ISO

#### 2. Setup Virtual Machine

Attached the proxmox iso image

![Alt Text](/materials/que1/Step1.png)

Proxmox runs on Debian Linux base

![Alt Text](/materials/que1/Step2.png)

Assigned 2 processors

![Alt Text](/materials/que1/Step3.png)

Allocated 2GB memory

![Alt Text](/materials/que1/Step4.png)

Used NAT network type

![Alt Text](/materials/que1/Step5.png)

Created a virtual disk of 20GB storage

![Alt Text](/materials/que1/Step8.png)

Enabled nested virtualization(Virtualize Intel VT-x/EPT or AMD-V/RVI)

![Alt Text](/materials/que1/Step6.png)

---

## 3. Install Proxmox on the VM

Proxmox installer booted while starting the vm

![Alt Text](/materials/que1/Step9.png)

Installing Proxmox VE by setting root password and email

![Alt Text](/materials/que1/Step10.png)
![Alt Text](/materials/que1/Step11.png)

---

## 4. Access Proxmox UI in local host machine

The Proxmox console after boot displays the IP address that can be used to access proxmox UI

![Alt Text](/materials/que1/Step12.png)

The IP address can be used to access the Proxmox UI in the local host machine

![Alt Text](/materials/que1/Step13.png)
![Alt Text](/materials/que1/Step16.png)

---

## 5. Create Another Virtual Machine Inside Proxmox

Uploaded fedora workstation iso image in Proxmox

![Alt Text](/materials/que1/Step14.png)

Created a virtual machine by allocating memory, hard
Disk, CPU similar to the previous process

![Alt Text](/materials/que1/Step17.png)

![Alt Text](/materials/que1/Step18.png)

![Alt Text](/materials/que1/Step19.png)

The virtual machine was setup and the internet access was also checked

![Alt Text](/materials/que1/Step20.png)

![Alt Text](/materials/que1/Step15.png)

---
