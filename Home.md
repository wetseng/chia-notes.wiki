# Chia Harvester Ubuntu Server with Plotman Automation

Download and install the ubuntu server on your harvester machine.

This write up is using Ubuntu Server 20.04 / 21.04 depends on your motherboard. Newer motherboard might required 21.04 kernel to function.

The main farmer is running on the Windows 10 GUI, so the final dst drive is in NTFS format. Format to whatever you prefer depends on your farmer setup.

## 1. Update ubuntu after installation
```shell 
sudo apt-get update
```
```shell 
sudo apt-get upgrade -y
```

## 2. Update timezone
```shell
sudo timedatectl set-timezone America/Los_angeles
```