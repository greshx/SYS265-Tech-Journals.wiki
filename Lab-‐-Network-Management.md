SNMP Overview
-
**Disclaimer:** This part is copied from Savannah Ciak because I didn't take any notes during that class and she takes incredible notes. I just want to have on my own page whenever I'm looking back through my work for study purposes.

(https://github.com/savannahc502/SavC-TechJournal-SYS265/wiki/Lab%3A-SNMP-Setup-for-Network-Management)

What is SNMP (Simple Network Management Protocol)?


What is SNMP (Simple Network Management Protocol)?

* SNMP is a network management set of protocols that can proactively monitor a system. The SNMP admin can set up automatic notifications of the network (like failed login attempts, thresholds of CPU utilization, etc). 
  * Systems can be queried about their general health: CPU Utilization, Disk Utilization and Status, Temperature, Memory, etc
  * SNMP is a method of network management. There is also proprietary agents, log-centric systems, and homegrown systems.
Zabbix, used on DevOps, is an example.

More SNMP Details:

* SNMP uses ports 161/UDP to listen, using a Client/Server pull method
  * Uses 162/UDP to respond to events that it has laid "traps" for
SNMP utilizes a community string, which is basically a password, sent in clear text & defaulted to “public”, is used to access Read-Only resources.
* Three Components: Managed Device, SNMP Service/Agent (Runs on the Device), Network Management System
  * The server that contains data collected by SNMP is called the Management Information Base (MIB)
  * Contains a Hierarchical List of Object Identifiers (OIDs)

--- 
Prerequisites
-
Set up web01: 10.0.5.200/24; web01-Name; usual setup

1. Add network adapter (net0) on your LAN segment.

2. Log in to web01, use nmtui to configure network connection and set the hostname:

<img width="403" height="349" alt="Screen Shot 2026-01-27 at 9 24 53 PM" src="https://github.com/user-attachments/assets/c1665871-cede-4c3e-8a93-113510d0ad94" />

<img width="307" height="177" alt="Screen Shot 2026-01-27 at 9 26 15 PM" src="https://github.com/user-attachments/assets/aa2af84e-d62c-412d-ada1-c8ba63c79fa1" />

3. Add a local admin user:

<img width="304" height="96" alt="Screen Shot 2026-01-27 at 9 29 59 PM" src="https://github.com/user-attachments/assets/368702fc-f83f-4e84-aba9-8950db6adb76" />

4. Create associated PTR and A records on ad01 (configured graphically using mgmt01):

<img width="581" height="409" alt="Screen Shot 2026-01-27 at 10 42 47 PM" src="https://github.com/user-attachments/assets/e9fdd151-1d29-4539-8ea5-e92838416b00" />

5. Exit and log in as local admin to test connectivity:

<img width="560" height="106" alt="Screen Shot 2026-01-27 at 9 44 36 PM" src="https://github.com/user-attachments/assets/f07de94f-8cd7-483c-aaa1-9a144f3ef361" />

---
Configure fw01's SNMP Service
-
1. Log in to wks01 and navigate to 10.0.5.2 (pfsense) in the browser.
2. Navigate to services > SNMP, and fill out the following:
- Select "Enable the SNMP Daemon and its controls"
- System Location: Lakeside
- System Contact: Savannah
- Read Community String: SYS265
- LAN for bind interface

<img width="428" height="493" alt="Screen Shot 2026-01-27 at 9 50 56 PM" src="https://github.com/user-attachments/assets/51f01a8b-9215-418b-9a7f-ee38961ad599" />

3. Blue button at the bottom of the screen to save.
4. Restart the SNMP service by pressing the red arrow.

<img width="737" height="113" alt="Screen Shot 2026-01-27 at 9 56 20 PM" src="https://github.com/user-attachments/assets/195b44de-78af-4672-86f8-b85039981610" />

---
Configure nmon01-miller
-
1. Add network adapter (net0) to your LAN segment.

2. Log in to non01, open nmtui and configure the network connection and set the hostname: 
<img width="481" height="429" alt="Screen Shot 2026-01-27 at 10 35 33 PM" src="https://github.com/user-attachments/assets/c9532c85-375d-4c14-b108-cb7e90e3c57b" />

<img width="379" height="219" alt="Screen Shot 2026-01-27 at 10 36 57 PM" src="https://github.com/user-attachments/assets/f0c524b5-6395-4bf2-8ec5-5c19ba0c7af7" />

3. Add an admin user:
<img width="354" height="115" alt="Screen Shot 2026-01-27 at 10 45 26 PM" src="https://github.com/user-attachments/assets/f0e85a55-024f-43d8-9d4e-984774c01a4c" />

4. Create associated PTR and A records on ad01 (configured graphically using mgmt01):
(refer to previous screenshot in prerequisites - it's basically the same)

5. Disable root login by running the following command, uncommenting permitrootlogin and changing it to no:
- sudo vi /etc/ssh/shhd_config
- :wq to save changes
<img width="185" height="159" alt="Screen Shot 2026-01-27 at 10 51 00 PM" src="https://github.com/user-attachments/assets/a45df92e-b482-40f2-a81e-33f60f29fbf5" />

6. 

---
Install and Test SNMP Client on nmon01
-
1. Run the following commands on nmon01:
- sudo dnf install net-snmp-utils net-snmp bind-utils
- nslookup 10.0.5.2
- snmpwalk -Os -c SYS265 -v2c fw01-miller system

---
Install SNMPD (a SNMP Server) on web01
-
1. ssh into web01 from mgmt01 (ssh miller.manly-loc@web01-miller).
2. sudo yum install net-snmp-utils net-snmp
3. backup the config file with sudo cp /etc/snmp/snmpd.conf /etc/snmp.conf.bak
4. vi snmpd.conf
5. edit the file so these are the only uncommented lines:
<img width="482" height="168" alt="Screen Shot 2026-01-29 at 1 44 01 PM" src="https://github.com/user-attachments/assets/7953484a-444a-4587-8941-372c4f97817f" />

6. Enter the following commands:
- systemctl enable snmpd
- systemctl start snmpd
- firewall-cmd --permanent --add-port=161/udp
- firewall-cmd --reload
7. Query web01 from nmon01 by running:
- nslookup 10.0.5.200
- snmpwalk -Os -c SYS265 -v2c web01-miller system

---
Install SNMP service on ad01 / Install SNMP Tools on MGMT01
-
1. Server manager on mgmt01 > all servers > right click ad01-miller > add roles and features
2. Keep defaults on everything > add snmp service in features > install
<img width="752" height="472" alt="Screen Shot 2026-01-29 at 1 58 58 PM" src="https://github.com/user-attachments/assets/29bee24c-4b5b-4bae-8605-5165b48d5c8c" />

3. Repeat step 2 except right click mgmt01-miller instead of ad01-miller in all servers > add roles and features
4. Keep deafults on everything > add snmp tools > install
<img width="751" height="426" alt="Screen Shot 2026-01-29 at 2 03 24 PM" src="https://github.com/user-attachments/assets/14fa848b-6ed7-4b30-98e9-b8c57ff314f4" />

---
Enable remote management on ad01
-
Remote Computer Management does not work immediately for the remote AD01 Server due to firewall restrictions. 
1. To fix this invoke a remote PowerShell session with AD01 from mgmt01.
<img width="640" height="41" alt="Screen Shot 2026-01-29 at 2 11 27 PM" src="https://github.com/user-attachments/assets/1ff4927c-e46b-496b-8697-71ff72030505" />

2. Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.
<img width="732" height="56" alt="Screen Shot 2026-01-29 at 2 13 24 PM" src="https://github.com/user-attachments/assets/a92889ad-969a-4e32-9961-0bfc23789191" />

3. Open remote computer management.
<img width="532" height="211" alt="Screen Shot 2026-01-29 at 2 14 13 PM" src="https://github.com/user-attachments/assets/a8ec073b-1642-4603-b1de-3a4b70c766c3" />

---
SNMP Service Security Properties on AD01
-
1. In remote computer managment, open snmp service properties.
<img width="746" height="393" alt="Screen Shot 2026-01-29 at 2 17 48 PM" src="https://github.com/user-attachments/assets/bc9cf685-2dff-4034-8c96-13ab44d5e587" />

2. Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01.
<img width="309" height="366" alt="Screen Shot 2026-01-29 at 2 20 59 PM" src="https://github.com/user-attachments/assets/8cb31e5e-d8d6-433f-857c-5365fbb6b9c9" />

3. Restart the SNMP service.
<img width="296" height="203" alt="Screen Shot 2026-01-29 at 2 22 14 PM" src="https://github.com/user-attachments/assets/af0931cf-3bab-4a9f-a595-23fb2110941a" />

---
Query AD01 from nmon01
-
1. From nmon01, find out how much snmp information is available. Provide the output of the SNMP system values on ad01 with the following commands:
<img width="946" height="155" alt="Screen Shot 2026-01-29 at 8 02 32 PM" src="https://github.com/user-attachments/assets/99feb601-8c02-41b2-a297-d4d43b47e607" />

---
Capturing SNMP packets nmon01 > web01
-
1. Install tcpdump on web01:
- sudo dnf install tcpdump
2. On web01, run:
- sudo tcpdump -i ens18 port 161 -c 10 -AAA
3. On nmon01, run your previous system query against web01:
- snmpwalk -Os -c SYS265 -v2c web01-miller system
4. Check back on web01 to see the tcpdump session on web01 that shows the clear text community string.

---
# Further Research

### TCP Dump

- tcpdump is a command-line tool used to capture and analyze network traffic flowing through your computer in real time.
- It is commonly used to troubleshoot connectivity issues, monitor suspicious activity, and confirm whether services or ports are working correctly.
- You must specify a network interface (like eth0 or ens18) so tcpdump knows where to listen for packets.
- Tcpdump allows filtering traffic by port number, IP address, or protocol (TCP, UDP, ICMP) to focus only on relevant data.
- Important flags include:

-i > select the interface

-c > limit the number of packets captured

-w > save captures to a file for later analysis

-n > prevent DNS resolution for faster output

- Tcpdump is a lightweight, fast alternative to GUI tools like Wireshark and is widely used by network administrators and security professionals for quick diagnostics.

Source: 
- https://opensource.com/article/18/10/introduction-tcpdump
- https://www.tcpdump.org/manpages/tcpdump.1.html

Community String
-
- An SNMP community string acts like a password that allows access to a device’s monitoring data through SNMP.
- Community strings are mainly used in SNMPv1 and SNMPv2, while SNMPv3 uses more secure authentication methods.
- Community strings are sent in plaintext, which means they can be captured easily using packet monitoring tools.
- Because of this security risk, access should be restricted and follow the principle of least privilege.
- SNMPv3 is preferred since it supports encryption and provides stronger protection for credentials and data.

Sources: 
- https://www.paessler.com/whatisansnmpcommunitystring

Object Identifiers (OIDs)
-
- An Object Identifier (OID) is part of SNMP and is used to uniquely identify specific pieces of information on a network device.
- OIDs are written as a series of numbers separated by dots, where each number represents a different level in a hierarchy.
- They help SNMP systems know exactly what data is being requested, such as device status, performance metrics, or configuration details.
- OIDs follow a structured format that identifies the organization, device type, and specific data point.
- The Management Information Base (MIB) translates OIDs into human-readable names, making them easier to understand and use.
- OIDs are essential for monitoring and managing network devices because they standardize how information is identified and accessed.

Source: 
- https://www.ittsystems.com/snmp-oid-versions-functionality/#wbounce-modal