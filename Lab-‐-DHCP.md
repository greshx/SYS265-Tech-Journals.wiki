In this mini lab, you establish DHCP services. There are two methods to choose from: PfSense or Windows. Dealer’s choice.

Requirements:
- Scope: .150 - .175
- CIDR: /24
- GW: FW’s LAN
- Use your DNS
---
First I needed to configure the firewall to use the right DNS server. 
1. Open wks01, navigate to system > general setup > DNS server settings.
2. Change DNS servers to 10.0.5.5, and hostname to ad01-miller.
---
I configured DHCP using pfsense.

1. Open wks01, look up 10.0.5.2 to access the pfsense login screen. Log in.
2. Navigate to services > DHCP server.
3. Check the box to enable DHCP server on the LAN interface.
4. Scroll down to primary address pool > address pool range > change the range to 10.0.5.150 - 10.0.5.175.
5. Change the DNS server to 10.0.5.5.
6. Leave everything else as defaults, scroll to the bottom of the page and click save.
7. After saving, at the top of the page click the green button for "apply changes".
---
Test DHCP by logging in to wks01 as your named domain admin.

Configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server.

1. Control panel > network and internet > network and sharing center > change adapter settings > ethernet > properties > IPv4 > Check "obtain IP address automatically" and "obtain DNS server address automatically".
3. Restart to apply changes.
2. Open powershell > run whoami + ipconfig /all, your ip address should be 10.0.5.150 (in the range of 10.0.5.150 - 10.0.5.175).
3. 

