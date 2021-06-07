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

Check current timezone setting
```shell
timedatectl
```
![check timezone](https://github.com/wetseng/chia-notes/blob/main/img/0%20-%20check%20time%20zone.PNG)


```shell
sudo timedatectl set-timezone America/Los_Angeles
```

## 3. Set static IP 
```shell
sudo nano /etc/cloud/cloud.cfg.d/subiquity-disable-cloudinit-networking.cfg
```
```shell
# make sure the configuration file contains the following line.
# network: {config: disabled}
```
![](https://github.com/wetseng/chia-notes/blob/main/img/0%20-%20cloud.cfg.PNG)
```shell
sudo nano /etc/netplan/00-installer-config.yaml
```
```shell
# change dcp4: yes -> no
#      addresses: [192.168.1.90/24]
#      gateway4: 192.168.1.1
#      nameservers:
#        addresses: [8.8.8.8,8.8.4.4]
```
```shell
sudo netplan apply
```
verifying
```shell
ip a
```
![](https://github.com/wetseng/chia-notes/blob/main/img/0%20-%20installer-config.ymal.PNG)
