The goal of this lab is to create the following infrastructure for my VMs:

<img width="340" height="510" alt="Screen Shot 2026-01-13 at 4 06 18 PM" src="https://github.com/user-attachments/assets/01652922-eb44-4a6c-9a40-f66c028d9ba9" />

---
fw01-miller setup
-
1. Add network adapters:
- Make sure your 'net0' adapter is assigned to LAN and your 'net1' adapter is assigned to WAN.
- net0 (LAN)
- net1 (WAN)

2. Configure the Firewall:
- Boot VM, select option 2 to set up the WAN IP address. Pick 1 (WAN). Reply 'n' to configure interface via DHCP.
- Enter your assigned IP address (mine is 10.0.17.119). Subnet bit count = 24.
- Enter the WAN IPv4 upstream gateway address (10.0.17.2). It should be set as the default gateway.
- Reply 'n' to configuring IPv6 address, enabling DHCP server on WAN, and reverting to HTTP as the WebConfigurator protocol.
- Your console should now look like this:
<img width="594" height="26" alt="Screen Shot 2026-01-13 at 4 27 51 PM" src="https://github.com/user-attachments/assets/ecb8e2a0-5cf8-450e-acd4-f94347df314a" />

- Select option 2 again to set up the LAN IP addresss. Pick 2 (LAN). Reply 'n' to configure interface via DHCP.
- Enter 10.0.5.2 as the LAN IP address. Subnet bit count = 24.
- Do not configure LAN IPv4 upstream gateway address. Reply 'n' to configure IPv6 address, enabling DHCP server on LAN, and reverting to HTTP as the WebConfigurator protocol.
- Your console should now look like this:
<img width="594" height="48" alt="Screen Shot 2026-01-13 at 4 34 53 PM" src="https://github.com/user-attachments/assets/0c701d51-c79d-4747-a1e5-16e72e2835cf" />

- Test connectivity by selecting 8, and pinging google.com (ping -c 4 google.com).
- We will come back to fw01 to complete the configuration through the web interface once we have a Windows 10 client to use.

---
wks01-miller setup
-
1. Add network adapter (net0) on your LAN segment.

2. Boot VM, Open lursrmgr.msc > users > add new user. Create a new local admin user (miller.manly-loc). Set password never expires, and add it to the 'administrators' group.

2. Rename the pc (wks01-miller) your PC will restart.

3. Turn off all privacy settings.

4. Open control panel > network and internet > network sharing center > change adapter settings > ethernet > properties > IPv4 properties > add the following information manually:

<img width="364" height="410" alt="Screen Shot 2026-01-14 at 12 41 33 PM" src="https://github.com/user-attachments/assets/e1e23336-533a-4df5-bd8c-f7ef32107ac1" />



fw01 GUI configuration
-
1. Search for 10.0.5.2 on google (LAN IP address) on wks01. This brings you to the pfsense login screen.

2. Sign in using the admin login and password (admin, pfsense).

3. Change the following settings, otherwise leave them as sefault:
<img width="405" height="404" alt="Screen Shot 2026-01-14 at 12 54 34 PM" src="https://github.com/user-attachments/assets/c1e760c8-a9fa-4672-a10b-b6a47c7279c7" />


<img width="372" height="101" alt="Screen Shot 2026-01-14 at 12 57 47 PM" src="https://github.com/user-attachments/assets/7904a786-2231-4f9a-8e11-898ffe8de378" />

<img width="407" height="132" alt="Screen Shot 2026-01-14 at 12 58 56 PM" src="https://github.com/user-attachments/assets/a124bf08-9231-48ab-8f45-09897ac8bead" />

4. Test if things are working properly: (Things did not work for me first try, I had to restart both VMs)

On wks01, open powershell. Make sure ping 10.0.5.2 and google.com both work.

On fw01, select 8 to get a shell, and ping champlain.edu.

---
ad01-miller setup
-
1. Add network adapter (net0) on your LAN segment.

2. Boot VM, change password on startup.

3. Set up the following configuration in sconfig:
- Select option 2 for computer name, change computer name to ad01-miller, restart.
- Select option 8 for network settings > network adapter index 1. Select 1 for set network adapter settings, and set a static ip address of 10.0.5.5, with a network mask of 255.255.255.0. Enter 10.0.5.2 for default gateway.
- Select option 8 again > network adapter index 1, Select 2 for preferred DNS server, set as 10.0.5.2.

Installing AD on the sever core
-
1. n ad01, in sconfig, select 15 to open a powershell CLI. Run the following commands:
- Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
- Install-ADDSForest -DomainName miller.local

2. When complete, you should be able to show that you are the Domain Admin account.
<img width="220" height="89" alt="Screen Shot 2026-01-14 at 3 34 08 PM" src="https://github.com/user-attachments/assets/77022563-c705-4085-82d7-90cf014ff4a4" />

---
MGMT01-miller setup
-