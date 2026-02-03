# Network Management Project
### Collaborators: Miller Manly, Elijah Gronlund, Jayden Falcone

## Overview
Our goal for this project was to monitor a rocky linux server (web01) and a windows server 2022 (ad01) through another rocky linux server (nmon01) using openNMS. We found openNMS by searching for open-source network monitoring systems, reviewing its Wikipedia page, and conducting additional research on its website. We chose openNMS because it is a highly capable open-source network monitoring platform known for its flexibility and wide range of monitoring features.

This assignment required independent learning and in-depth research since only the project requirements and deliverables were given, with no step-by-step implementation instructions.

---

## Pre-Requisites
- Make sure that all VMs are happy and there are no errors
   - firewall
   - ad server
   - web server
   - management server
   - monitoring server
   - workstation
- Traffic flows through VMs with no errors
  - Can troubleshoot this with pings
- Internet access - AD is working and DNS names are resolving
- SNMP Services are installed on relevant VMs and are happy
  - Test with SNMP traps sent from nmon01 to the VMs you want to monitor
      - snmpwalk -Os -c SYS265 -v2c <VM hostname> system

---

## Installation / Configuration

### Set up PostgreSQL

1. Run the following commands on nmon01 to install PostgreSQL12:
~~~
sudo dnf -y install postgresql-server postgresql
sudo postgresql-setup --initdb --unit postgresql
sudo systemctl enable --now postgresql
sudo -i -u postgres createuser -P opennms
Create password, then enter it again.
sudo -i -u postgres createdb -O opennms opennms
sudo -i -u postgres psql -c "ALTER USER postgres WITH PASSWORD 'YOUR-POSTGRES-PASSWORD';"
(Literally write down the words "ALTER USER..." and then add the password you created into the apostrophes)
sudo vi /var/lib/pgsql/data/pg_hba.conf
~~~
2. Change the following configs so the file looks like this: (Only changing the text highlighted in red)
<img width="450" height="282" alt="Screen Shot 2026-01-30 at 7 13 34 PM" src="https://github.com/user-attachments/assets/f94d6f00-8e67-4983-9f72-ef5b833cb376" />

esc > :wq to save config

~~~
sudo systemctl reload postgresql
~~~

---

### Install and configure the core instance

1. Run the following commands on nmon01 to install the core instance:
~~~
sudo dnf -y install https://yum.opennms.org/repofiles/opennms-repo-stable-rhel8.noarch.rpm
(Important: rhel8 with a lowercase l not a 1)
sudo rpm --import https://yum.opennms.org/OPENNMS-GPG-KEY
sudo dnf -y install opennms
sudo dnf -y install epel-release
sudo dnf -y install R-core
sudo dnf config-manager --disable opennms-repo-stable-*
sudo -u opennms vi /opt/opennms/etc/opennms-datasources.xml
~~~
2. Change the following configs so the file looks like this: (Changing usernames/passwords for opennms and opennms-admin)
<img width="981" height="534" alt="Screen Shot 2026-01-31 at 4 28 40 PM" src="https://github.com/user-attachments/assets/6de8f249-3581-416f-af20-8a109b974807" />

esc > :wq to save config

~~~
sudo /opt/opennms/bin/runjava -s
sudo /opt/opennms/bin/install -dis
sudo systemctl enable --now opennms
~~~

3. Configure the firewall:
~~~
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --permanent --add-port=8980/tcp
sudo firewall-cmd --permanent --add-port=162/udp
sudo firewall-cmd --permanent --add-port=10162/udp
sudo firewall-cmd --permanent --add-forward-port=port=162:proto=udp:toport=10162
sudo systemctl reload firewalld
~~~

---

### First login

1. Open http://SERVER_IP:8980/opennms in the web browser of wks01 (Or any machine with a browser).
2. Log in with with the default user name and password. (admin admin)
3. Click admin → Change Password in the navigation bar.
4. Use admin as the current password, then enter and confirm a new password in the appropriate boxes.
5. Click Change Password.
6. Log out, then log in with your new password.
7. You should now be on a page that looks like this:
<img width="788" height="480" alt="Screen Shot 2026-01-31 at 8 43 56 PM" src="https://github.com/user-attachments/assets/2e54e523-3c44-4187-abbd-21c930bc6700" />

---

### Testing SNMP Traps with OpenNMS

1. To test connectivity with SNMP Traps and OpenNMS:
- SSH into nmon01-yourname and run:
  - snmptrap -v 2c -c SYS265 10.0.5.11:10162 ‘’ 1.3.6.1.4.1.2021.991.17 .1.3.6.1.2.1.1.6.0 s "Milky Way"
- Your configuration works as expected when you see an SNMP trap event in the web UI.
- Log in to the web UI.
- Click Status → Events → All events.
- Verify you received a uei.opennms.org/generic/traps/EnterpriseDefault event
<img width="758" height="440" alt="Screen Shot 2026-01-31 at 11 12 16 PM" src="https://github.com/user-attachments/assets/d60a03f1-e061-4c2a-bcea-5ec31e97800d" />

---

### Adding hosts to opennms

1. Log into your OpenNMS web console, go to the main navigation menu, click manage inventory > provisioning requisitions. Then create a new requisition (example uses miller.nodes).
<img width="456" height="500" alt="Screen Shot 2026-02-01 at 4 08 33 PM" src="https://github.com/user-attachments/assets/4412f85e-6f61-4ca6-b27a-48b79df72177" />
<img width="562" height="254" alt="Screen Shot 2026-02-01 at 4 11 13 PM" src="https://github.com/user-attachments/assets/6cd3b500-ccad-4fff-9c6c-3d8b4d204332" />

2. There are two ways to add monitored nodes to openNMS: Individually adding each node on your network or providing an IP address range. In this demonstration, we added the nodes individually. Select quick add node and create 2 nodes using the requisition you created in step 1, IP address of the node you want to monitor, and set the node label as the machine hostname for consistency.
<img width="610" height="354" alt="Screen Shot 2026-02-01 at 4 13 24 PM" src="https://github.com/user-attachments/assets/c189c735-0d4b-4473-828c-4b7c0db3e262" />

3. After clicking edit, you should see both nodes. (This example uses web01-miller and ad01-miller)
<img width="764" height="391" alt="Screen Shot 2026-02-01 at 4 18 22 PM" src="https://github.com/user-attachments/assets/363377f4-c5bc-41bc-80df-d8dd1fde1ece" />

---

### Testing Alerts: Hosts Go Down / Hard Drive Threshold

OpenNMS will detect when any of the nodes it is monitoring goes down by default. It determines this based on power levels from SNMP data and/or the inability of the OpenNMS server to ping (ICMP) the nodes. However it does not send alerts for high hard drive thresholds by default. So some configuration is needed to send notifications to your dashboard.

1. Navigate to administration > Configure OpenNMS
<img width="362" height="215" alt="Screen Shot 2026-02-01 at 8 30 26 PM" src="https://github.com/user-attachments/assets/381e178b-76fc-4311-9518-268f38658529" />

2. Under event management, turn notification status on, then click update.
<img width="362" height="129" alt="Screen Shot 2026-02-01 at 8 31 21 PM" src="https://github.com/user-attachments/assets/86b43e35-1094-4f8a-ade2-bc13630558b3" />

3. Navigate to Configure Notifications in the same section of settings > Configure Event Notifications.
- Make sure High Threshold and nodeDown are turned on.
<img width="730" height="406" alt="Screen Shot 2026-02-01 at 9 04 49 PM" src="https://github.com/user-attachments/assets/cbae0f9c-0047-44be-b488-22a7f60740f9" />

---

- To test notifications of hosts going down, shut down your nodes (web01-miller + ad01-miller in this example). Alerts may not appear immediately, but should within a few minutes. Opennms only checks the nodes once every 5 minutes. Make sure the notification bell on your dashboard is green, and reload the page if you do not see the notifications. If your alerts are working, your dashboard should look like this:

<img width="791" height="520" alt="Screen Shot 2026-02-01 at 8 43 47 PM" src="https://github.com/user-attachments/assets/d9bf4bb4-ce9f-4fd1-b496-e99aa5d53c03" />

---

- To test notifications of hard drive thresholds, navigate to configure thresholds under the administration tab > edit hrstorage
- OpenNMS by default has a threshold monitoring disk space for above 90% that triggers after 2 cycles.
- Click edit and change the trigger to 1 cycle

<img width="752" height="242" alt="Screen Shot 2026-02-02 at 3 02 50 PM" src="https://github.com/user-attachments/assets/e39f00bb-fe67-4fe1-884a-67c44ca9223d" />

- On the node you want to test (web01 in our case), enter the following commands to bring disk space beyond 90%:
~~~
df -h /        
Use this command to see how much disk space is currently being used by your system.
Depending on how much is currently being used adjust the file size accordingly so your system will end up around 92%.
sudo fallocate -l 25G /var/tmp/disk-space-test.img
                  ^^^
Change this value accordingly.
~~~
- After the test concludes, you should see an alert under monitoring > events: 
<img width="734" height="43" alt="Screen Shot 2026-02-02 at 3 01 47 PM" src="https://github.com/user-attachments/assets/c7fec74b-0ceb-4403-a3d8-1d0d90159d54" />

- To conclude the test, remove the file adding disk space to web01:
~~~
sudo rm /var/tmp/disk-space-test.img
sync
~~~

--- 

## Pros / Cons of OpenNMS

### Pros

- **Free and open-source** - There are no licensing fees associated with OpenNMS, which makes it attractive for schools, labs, startups, or IT teams on a budget. You can also inspect or modify the source code if you want full control, and make 100% sure it is completely trustworthy software before you implement it.
- **Works well in mixed environments** - OpenNMS can monitor Linux, Windows, virtual machines, and network hardware together, which is very useful if your infrastructure isn’t all one platform.
- **Scales very well** - OpenNMS is built to handle hundreds or even thousands of servers and network devices, making it a solid choice as an organization grows.

### Cons

- **User interface** - The web UI works, but it isn't very modern or intuitive. It looks old, isn't very snappy, and we found even some basic tasks require lots of digging through menus that are quite confusing at times.
- **No out-of-the-box real time monitoring** - OpenNMS doesn't do real time monitoring, instead it only checks it's nodes for alerts every 5 minutes, and this cannot be changed without extensive configuration. This can be annoying for testing or cause real issues if you need real time monitoring on your systems.
- **Limited support** - The support for OpenNMS is pretty lacking. Their installation documentation is very good but their official documentation for configuring alerts and tests requires more extensive research. Outside documentation from other sources was much more helpful.

---

## Sources:
- docs.opennms.com/horizon/30/operation/provisioning/getting-started.html
- https://docs.opennms.com/horizon/30/deployment/core/getting-started.html
- https://www.tecmint.com/add-hosts-in-opennms-monitoring/
- https://docs.opennms.com/horizon/35/operation/quick-start/thresholding.html
- https://opennms.discourse.group/t/custom-disk-space-thresholds/2967/2
- https://opennms.discourse.group/t/not-getting-snmp-data-in-opennms/1250
- https://www.itechcode.com/2018/02/11/top-3-advantages-disadvantages-opennms/