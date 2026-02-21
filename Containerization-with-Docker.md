---

The goal of this lab is to set up a new VM running Ubuntu Server 24.04.2, install/configure docker, and complete a series of activities to get familiar with the software.

---
## Initial Setup - docker01

- Add network adapter (net0) to your LAN segment.
- Snapshot VM.
- Login as champuser.

## Add a static IP

~~~
sudo nano /etc/netplan/50-cloud-init.yaml
~~~
Configure the file like this to add static IP address 10.0.5.12:

<img width="581" height="216" alt="Screen Shot 2026-02-08 at 6 40 27 PM" src="https://github.com/user-attachments/assets/86bb3c13-f47c-465e-aa10-e35f265a1098" />

^O > [enter] > ^X to save the file
~~~
sudo netplan apply
~~~
Verify the new configurations:

<img width="380" height="154" alt="Screen Shot 2026-02-08 at 6 55 36 PM" src="https://github.com/user-attachments/assets/b6b32a6f-bec0-47ae-b29e-02a729a43daf" />

## Change and set VM hostname

~~~
sudo hostnamectl set-hostname docker01-miller
sudo nano /etc/hosts
~~~
Update the file with your new hostname:

<img width="351" height="122" alt="Screen Shot 2026-02-08 at 7 08 24 PM" src="https://github.com/user-attachments/assets/405f5d51-a4a0-425a-be7f-f21dcef7c914" />

~~~
sudo nano /etc/cloud/cloud.cfg
~~~
Update the file so preserve_hostname is set to true:

<img width="430" height="33" alt="Screen Shot 2026-02-08 at 7 25 19 PM" src="https://github.com/user-attachments/assets/eaad5e5f-ed70-4977-a3b3-dbf7c74fc478" />

~~~
sudo systemctl reboot
~~~

## Add a new admin user:

~~~
sudo passwd champuser -change the password (best practice for any VM)
sudo adduser miller
sudo adduser miller sudo
id miller
su - miller
~~~

## Disable Root Login

~~~
sudo nano /etc/ssh/sshd_config
~~~
Change PermitRootLogin to no: 

<img width="136" height="74" alt="Screen Shot 2026-02-08 at 8 41 48 PM" src="https://github.com/user-attachments/assets/74dcaf4f-2157-4101-8e70-fa96d150eb51" />

~~~
sudo service ssh restart
sudo service ssh start
~~~

## DNS Records

- Create new A and associated PTR records for docker01 on ad01 (configured graphically using mgmt01):

<img width="590" height="362" alt="Screen Shot 2026-02-08 at 8 49 16 PM" src="https://github.com/user-attachments/assets/aef24f76-91b2-4e81-a0cc-4525be74f1e5" />

## Installing Docker

~~~
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl status docker
(You should see the active service running)
~~~

<img width="561" height="150" alt="Screen Shot 2026-02-09 at 1 09 08 PM" src="https://github.com/user-attachments/assets/dd1ad21f-4aa0-4c9a-8216-727e40c9c895" />

## Dockerized Wordpress

- In order to be able to copy-paste the script into the docker VM, ssh into the VM from mgmt01.
- Pull up the github page for the docker script in microsoft edge: https://github.com/docker/awesome-compose/blob/master/wordpress-mysql/compose.yaml
~~~
mkdir -p ~/wordpress-docker
cd ~/wordpress-docker
nano docker-compose.yml
~~~
- Copy-paste the script from the github page into the file (left click in the vm paste)
<img width="883" height="505" alt="Screen Shot 2026-02-10 at 12 05 52 AM" src="https://github.com/user-attachments/assets/eab6af19-ff4d-427c-af0e-09ac56b0881c" />

~~~
sudo docker compose up -d
sudo docker ps
~~~
Navigate to your new site: http://docker01-miller:80

Set it up!

<img width="785" height="453" alt="Screen Shot 2026-02-10 at 12 32 20 AM" src="https://github.com/user-attachments/assets/f9583016-bd30-4688-811b-f79428c71a1a" />


