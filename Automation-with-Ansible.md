---
This goal of this lab is to install ansible on a controller and two subsystems, connect them to my network, and use them to set up automatic configurations/software deployments throughout the network. First, we configure the VM's with the usual muscle memory. We snapshot, disable root login, connect the systems to our network, change hostnames, and add sudo users. Next, we can start installing and configuring our ansible to complete the tasks in the lab.

---
## Inital Setup
- Add network adapters to LAN
- Snapshot VMs
- Change root password: `sudo passwd root`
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
Ansible Galaxy is similar to Docker Hub, and contains a rich set of Ansible scripts.  We are going to use a relatively simple script that installs an administration tool on Rocky server.

`ansible-galaxy install semuadmin.webmin -p roles/`

Configure the inventory so that ansible2 is in the webmin group. Create a playbook called webmin.yml within the roles directory that has the displayed content. Recall that there are 2 OS families in play for ansible here: Redhat and Rocky (syntax hint). Don't use tabs, use two spaces for indentation.

<img width="201" height="222" alt="Screen Shot 2026-02-22 at 12 43 18 AM" src="https://github.com/user-attachments/assets/13a6165d-a564-430f-9ac0-678752d8fc0b" />

Ansible02 is running Rocky Linux. Rocky and CentOS are both part of the redhat family, however the file we downloaded from galaxy seen above  needs to specify Rocky instead of Redhat so there are no errors during playbook deployment.

`sudo vi roles/semuadmin.webmin/tasks/webmin.yml`

<img width="386" height="583" alt="Screen Shot 2026-02-22 at 1 37 35 AM" src="https://github.com/user-attachments/assets/24c633e8-e6cf-4aa3-a4f4-9357cacb100c" />

From the Ansible directory, run `ansible-playbook -i inventory.txt roles/webmin.yml`

---
## Login to webmin
- On mgmt, navigate to https://ansible02-miller.miller.local:10000
- Log in as root

<img width="665" height="283" alt="Screen Shot 2026-02-22 at 1 42 41 AM" src="https://github.com/user-attachments/assets/61da6837-3f6e-4c00-98b1-74cee536e85f" />

---
## Ansible Galaxy
We need to deploy a different role to ansible01-miller. Browsing ansible galaxy I chose this source: https://galaxy.ansible.com/ui/standalone/roles/mauromedda/ansible_role_git/documentation/

Installing the Playbook:

<img width="605" height="187" alt="Screen Shot 2026-02-22 at 1 55 43 AM" src="https://github.com/user-attachments/assets/5575d00d-c537-44a1-b577-9a3447145e2b" />

Configurations: `sudo vi roles/git.yml`

<img width="333" height="116" alt="Screen Shot 2026-02-22 at 2 02 04 AM" src="https://github.com/user-attachments/assets/3d432cdc-541c-4012-8f5e-298de970bbe4" />

Deployment: `ansible-playbook -i inventory.txt roles/git.yml`

<img width="672" height="164" alt="Screen Shot 2026-02-22 at 2 05 25 AM" src="https://github.com/user-attachments/assets/dda0a41f-8333-4043-a407-8f06196b7e7d" />

---
# Windows Automation

---
## Preparing mgmt01 for ansible

Make sure OpenSSH is running on mgmt01:
In admin powershell:
~~~
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
~~~

Set Powershell to be the Default Shell for SSH:
~~~
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
~~~

---
## SSH into mgmt01
Update your inventory file to add a new group called windows with mgmt01-yourname as the host in that group.  Also include the variables associated with that group [windows:vars]:

<img width="343" height="115" alt="Screen Shot 2026-02-22 at 3 16 31 AM" src="https://github.com/user-attachments/assets/2dd4c606-3d58-4a4f-a84e-fe88737e6fec" />

Add wks1 to your inventory under the windows category and rerun the win_ping. You should get an error.
You can fix this in one of two ways. The first would be to ssh into wks1 first and accept the key. The second would be to ignore unknown hosts and you would do so by adding the following file to the directory in which you are running your ansible commands:

<img width="336" height="37" alt="Screen Shot 2026-02-22 at 3 38 00 AM" src="https://github.com/user-attachments/assets/39196b99-0150-4bb2-98a4-b2b898275046" />

---
## SSH into wks01

Open port 22/tcp on wks01:
~~~
netsh advfirewall firewall add rule name="Open Port 22" dir=in action=allow protocol=TCP localport=22
netsh advfirewall firewall add rule name="Open Port 22" dir=out action=allow protocol=TCP localport=22
~~~
`Set-ExecutionPolicy unrestricted`

Next we need install OpenSSH server on wks01, since ssh does not work on wks01 naturally. OpenSSHUtils is in features, but even when enabled this built-in version of openssh on windows is not fully compatible with non-Windows systems or distributions. This is not great for Ansible playbooks, which is why we need OpenSSH on networks with different operating systems/distributions.

To enable the SSH server on a Windows 10/11 workstation for inbound connections, go to Settings > Apps > Optional Features, select "Add a feature," install OpenSSH Server, and then start the service in services.msc by setting it to "Automatic". Ensure the firewall permits port 22.

<img width="488" height="168" alt="Screen Shot 2026-02-22 at 5 37 19 PM" src="https://github.com/user-attachments/assets/44e67a7e-aefe-431e-97bf-7b382815b7de" />

Now we need to tell wks01 to use powershell as the default shell for ssh instead of defaulting to cmd, just like on mgmt01:
~~~
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
~~~

Now our playbook should run on both machines:

<img width="750" height="130" alt="Screen Shot 2026-02-22 at 5 51 01 PM" src="https://github.com/user-attachments/assets/75dd3ec5-027b-4efa-b37f-99026f4ee99d" />

---
## Software deployment using win_chocolatey
Construct a new playbook within the roles directory called windows_software.yml. This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role. The list of tasks below will use a module called win_chocolatey which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

<img width="874" height="349" alt="Screen Shot 2026-02-22 at 6 07 44 PM" src="https://github.com/user-attachments/assets/149096a0-20de-49c6-8080-78259664a772" />

Before running the choclately install script a second time, I added NotePad++ to the specified applications.

<img width="408" height="155" alt="Screen Shot 2026-02-22 at 6 22 55 PM" src="https://github.com/user-attachments/assets/724cc30a-a355-456e-9566-16eacad9250a" />

Now notepadplusplus is included in the list of installed packages on mgmt01:

<img width="439" height="150" alt="Screen Shot 2026-02-22 at 6 48 49 PM" src="https://github.com/user-attachments/assets/b5ea40c9-3d92-4d9a-91b4-562b6d8f8af3" />
