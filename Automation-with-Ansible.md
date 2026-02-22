---
This goal of this lab is to install ansible on a controller and two subsystems, connect them to my network, and use them to set up automatic configurations/software deployments throughout the network. First, we configure the VM's with the usual muscle memory. We snapshot, disable root login, connect the systems to our network, change hostnames, and add sudo users. Second, we start installing and configuring our services.

---
## Inital Setup
- Add network adapters to LAN
- Snapshot VMs
- Disable root login on all VMs:
  - `sudo vi /etc/ssh/sshd_config`
    - Change: `PermitRootLogin no`
  - `sudo systemctl restart ssh` - Ubuntu
  - `sudo systemctl restart sshd` - Rocky

---
## Networking
### controller - ubuntu

`sudo nano /etc/netplan/50-cloud-init.yaml`

Configure the file like this to add a static IP address:

<img width="581" height="219" alt="Screen Shot 2026-02-21 at 6 09 56 PM" src="https://github.com/user-attachments/assets/0d481e0a-9a03-42ac-a2a9-0b548bd986fa" />

`sudo netplan apply`

Verify the new configurations:

<img width="545" height="159" alt="Screen Shot 2026-02-21 at 6 19 05 PM" src="https://github.com/user-attachments/assets/889d4f9a-e5b2-4827-af2c-69025584ca92" />

Set the system hostname:

`sudo hostnamectl set-hostname controller-miller`

`sudo nano /etc/hosts`

Update the file with your new hostname:

<img width="351" height="122" alt="Screen Shot 2026-02-08 at 7 08 24 PM" src="https://github.com/user-attachments/assets/405f5d51-a4a0-425a-be7f-f21dcef7c914" />

`sudo nano /etc/cloud/cloud.cfg`

Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

`sudo systemctl reboot`

Test connectivity on reboot:
`ping -c 2 google.com`

You may run into a problem when trying to nslookup ad01-miller where linux doesn't know how to append miller.local automatically to the domain. If this is happening, you just need to tell linux to add it:
`sudo nano /etc/systemd/resolved.conf` then add DNS and domain under [resolve]:

<img width="893" height="502" alt="Screen Shot 2026-02-21 at 8 05 14 PM" src="https://github.com/user-attachments/assets/3e4b880f-3465-42ac-98a9-6f6c6cf1bc8d" />

`sudo systemctl restart systemd-resolved`

Now you should see:

<img width="399" height="129" alt="Screen Shot 2026-02-21 at 8 08 10 PM" src="https://github.com/user-attachments/assets/969fc8c0-1b27-4ccd-8698-9cd9660809cd" />

### ansible01+02 - rocky
- `sudo nmtui` to change hostname and IP:
  - ansible01-miller: 10.0.5.91/24
  - ansible02-miller: 10.0.5.92/24
  - 10.0.5.2 Gateway/Firewall
  - 10.0.5.5 DNS
  - miller.local Domain
- `sudo systemctl restart NetworkManager`
- test connectivity: `ip a` = 10.0.5.XX + `ping -c 2 google.com`

### Create associated PTR and A records for all 3 of the new machines IP's on ad through mgmt01:

<img width="631" height="381" alt="Screen Shot 2026-02-21 at 6 55 03 PM" src="https://github.com/user-attachments/assets/384fa35b-ad7a-4568-9d8b-d5a8c11a781e" />

---
## Users
### controller
- Create 2 sudo users: `sudo adduser miller` `sudo adduser deployer`
- `sudo usermod -aG sudo USERNAME`

### ansible01+02
- user "deployer should already exist on both machines, create it if it doesn't
- `sudo passwd deployer`
  - passwords for deployer should be the same
- `usermod -aG wheel deployer`

---
## Installing Ansible
- On controller: `sudo apt install ansible sshpass python3-paramiko`
- Create the directory and file /etc/sudoers.d/sys265 on all Linux systems: `sudo vi /etc/sudoers.d/sys265`
- Add the following line to those files. That will allow the deployer sudo user to elevate without a password, which is essential for ansible deployments:

<img width="626" height="71" alt="Screen Shot 2026-02-21 at 10 33 13 PM" src="https://github.com/user-attachments/assets/c64e7d3d-f9f8-4144-b060-7ff5bf5226e9" />

As the deployer user on controller, create an RSA keypair with a passphrase protected private key and using ssh-copy-id, add deployer@controller's public key to the deployer accounts on ansible01 and ansible02.
- On controller-miller, `ssh-keygen` to generate the key
- Copy the key to the other two boxes with `ssh-copy-id -i /home/deployer/.ssh/id_XXXXXXX.pub deployer@hostname`
- `eval $(ssh-agent)` will start the ssh agent
- `ssh-add -t 14400` will increase the time needed before authenticating again (4 hours in this case)

ssh-agent allows you to decrypt your private key, in this case for 4 hours so that you only have to type your passphrase once every four hours. The eval command will test to see if ssh-agent is running, and if not, it will run it.

---
## First Run
Setup the following directory hierarchy and inventory file on controller-yourname:

<img width="449" height="290" alt="Screen Shot 2026-02-21 at 11 09 12 PM" src="https://github.com/user-attachments/assets/4a4c7408-91a8-486c-838e-cf12829bb2d2" />

Try a few ad-hoc operating system commands similar to the use of id below:

<img width="776" height="61" alt="Screen Shot 2026-02-21 at 11 10 39 PM" src="https://github.com/user-attachments/assets/af435b0b-b031-44d6-ad1b-1c6bfcb859e5" />

Examples deliverable:

<img width="460" height="185" alt="Screen Shot 2026-02-21 at 11 11 59 PM" src="https://github.com/user-attachments/assets/3d5ca7c2-1a99-44d7-96ed-fb0285209fb3" />

Update your inventory to categorize your ansible2 host by type. Then test ping against just the hosts under the [webmin] tag:

<img width="460" height="151" alt="Screen Shot 2026-02-21 at 11 18 05 PM" src="https://github.com/user-attachments/assets/1ad4d70a-3778-4fd7-8c76-8c9a32f5ad51" />

---
## Webmin Playbook Installation
[Ansible galaxy](https://galaxy.ansible.com/ui/) is similar to Docker Hub and contains a rich set of Ansible scripts. We are going to use a relatively simple script that installs an administration tool on our Centos server.