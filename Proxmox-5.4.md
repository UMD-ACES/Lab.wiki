# Proxmox 5.4

## Disk Image
* Size: 50GB

## VM Template Recommendation:
* RAM: 4096 MB
* CPU: 2 cores + 2 threads

## OS Installation

Options for partitions:
* swapsize: 0
* maxroot: 10GB

## OS Configuration
* Change pve (proxmox) package from enterprise to no-subscription
  * Comment out the enterprise repository in /etc/apt/sources.list.d/pve-enterprise.list
  * Add no-subscription repository /etc/apt/sources.list
  * Used items in this article: https://pve.proxmox.com/wiki/Package_Repositories#_proxmox_ve_no_subscription_repository
* Set hostname to "proxmox"
  * `hostnamectl set-hostname proxmox`
  * Changed /etc/hosts
  * Changed /etc/hostname
  * `hostname proxmox`
* Force new password after first successful login
  * `chage -d 0 root`
* Removal of SSH keys generated during installation
  * Deleted /root/.ssh/id_rsa; /root/.ssh/id_rsa.pub; /root/.ssh/authorized_keys
* Change banner
  * Edit /usr/bin/pvebanner
* Add banner contents to SSH
  * Added `Banner /etc/issue` to /etc/ssh/sshd_config