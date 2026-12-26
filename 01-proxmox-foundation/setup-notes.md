# Phase 1: Proxmox VE Foundation & Ubuntu Onboarding

## Hardware & Environment
* **Host:** Dell OptiPlex 5070 Micro MFF Desktop PC (32GBs RAM)
* **Hypervisor:** Proxmox VE
* **Base VM:** Ubuntu Server

## Installation & Post-Install Fixes
1. **Proxmox VE Installation**
   * Flashed Proxmox VE ISO to USB, booted the OptiPlex, and completed bare-metal installation.
   * Configured static management IP, gateway, and DNS for web GUI access (`https://<PROXMOX_IP>:8006`).
2. **GRUB Display Fix (`Input Signal Out of Range`)**
   * Resolved display scaling/resolution errors during boot by updating GRUB console parameters and running `update-grub`.
3. **Repository / Licensing Warning Cleanup**
   * Disabled the default enterprise repository (requiring a paid subscription) and enabled the `pve-no-subscription` repository for lab updates.
   * Ran `apt update && apt full-upgrade -y` to bring the hypervisor current.

## Onboarding the First VM (Ubuntu Server)
1. Uploaded the Ubuntu Server ISO to Proxmox local storage.
2. Created VM (`100`) with allocated vCPU, RAM, disk, and default Linux Bridge (`vmbr0`).
3. Completed OS installation, enabled SSH for remote management, updated packages, and verified outbound internet connectivity.
