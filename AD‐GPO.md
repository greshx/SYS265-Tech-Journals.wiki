## Overview
AD (Active Directory) Group Policy & SW (Software) Deployment. Setup a GPO (Group Policy Object) and deploy Application.

An Organizational Unit (OU) in Windows Active Directory is a way to organize users, computers, and other objects inside a domain. It lets administrators arrange policies in a clear, layered structure that’s easy to see and manage. OUs help control computer settings, user settings, and permissions for all devices and users within the domain.

Active Directory Group Policies are rules that control what users and computers can do. They affect both user accounts and computer systems.
- When a computer starts up, computer policies are read and applied.
- When a user logs in, user-specific policies are applied.
- **Computer policies** control system settings and behavior for the entire device, no matter who logs in.
- **User policies** apply only to individual user accounts.
- Group Policy Objects (GPOs) are applied in order: first the local policies on the computer, then domain-level GPOs, and then any GPOs linked to Organizational Units (OUs).

---
## Prepare an OU, user & workstation
-  Set the AD stage to deploy a software package with the "Test OU" folder. Additionally, move the miller.manly user and wks01-miller to that new OU:

<img width="368" height="225" alt="Screen Shot 2026-02-26 at 1 16 20 PM" src="https://github.com/user-attachments/assets/688a8751-3c33-412e-9bc2-aa4587be3aba" />

> For easier deletion, uncheck the "protection from accidental deletion" choice when creating the new OU folder

---
Use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

> To open PowerShell on a managed server, right-click on the server name in server manager and choose Windows PowerShell.
~~~
New-ADOrganizationalUnit -Name 'Insert OU Name' -ProtectedFromAccidentalDeletion $FALSE
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Move-ADobject 'CN=object_name,OU=OU_name,DC=domain,DC=domain(local)' -TargetPath 'OU=new_ou,DC=domain,DC=domain(local)'
Remove-ADOrganizationalUnit -Identity "OU=OU_name,DC=domain,DC=domain(local)" -Recursive -Confirm:$false
~~~

<img width="466" height="250" alt="Screen Shot 2026-02-26 at 1 30 41 PM" src="https://github.com/user-attachments/assets/63a4acc9-96b1-419a-b64d-d8ea07e4e4e3" />

<img width="361" height="202" alt="Screen Shot 2026-02-26 at 1 32 11 PM" src="https://github.com/user-attachments/assets/5d81bd0c-6ff2-4189-aaf7-c738fca3e995" />

---
## Deploying Software via GPO
One popular GPO feature is deploying software across an AD domain.

- On MGMT01, download the current Putty x64-bit Windows Installer Package.

<img width="493" height="177" alt="Screen Shot 2026-02-26 at 2 05 36 PM" src="https://github.com/user-attachments/assets/63ac752e-0d04-4f45-8a14-2b78a198c48f" />

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it:

- First, fix the features on MGMT01:
  - Server Manager > All servers > Right Click MGMT > Add Roles and Features

<img width="233" height="255" alt="Screen Shot 2026-02-26 at 2 07 40 PM" src="https://github.com/user-attachments/assets/bd03dad1-0ca5-4d9d-b350-fc09690b5669" />

- Select the roles above and finish the installation to update mgmt01-miller for use as a as a share location.
- Run the following [Net Shell (netsh)](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh) command on mgmt01 to open the firewall for managing the File Server: 

`netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

- Server Manager > File and Storage Services > Shares > Tasks > New Share > Choose the SMB Quick Share Option > Choose the MGMT server > Name = Software
- Copy the putty install msi file > Right click the new share and select "open share" > Paste the file into the share

<img width="369" height="330" alt="Screen Shot 2026-02-26 at 2 25 38 PM" src="https://github.com/user-attachments/assets/08820336-5302-4d39-8296-8cadb0b04289" />

- To demonstrate access to the Software Share on wks01-miller with a regular named user account, press win + r and search for \\mgmt01-miller\Software directly. Do not browse.
> You may need to turn on network sharing on wks01 and reboot.

<img width="664" height="348" alt="Screen Shot 2026-02-28 at 11 22 27 PM" src="https://github.com/user-attachments/assets/32cff288-a7be-4f44-b138-c86c71c122c8" />

---
### GPO Creation
- First, install the "Group Policy Management" feature on mgmt01-miller with server manager.
- With the new feature on mgmt01-savannah, create a new GPO named ‘Deploy SW’ within the Software Deploy OU.

<img width="334" height="197" alt="Screen Shot 2026-03-01 at 2 21 01 PM" src="https://github.com/user-attachments/assets/b1dcfbd9-9580-4ab2-b861-3cd2443bf71b" />

- All servers > mgmt01-miller > tools > forest > miller.local > Click on Software Deploy > Create a GPO on this domain > Name it "Deploy SW"

<img width="249" height="181" alt="Screen Shot 2026-03-01 at 2 29 05 PM" src="https://github.com/user-attachments/assets/f3436d01-e260-45ca-85e6-7fccd973e793" />

- Edit the new GPO by creating a new Software installation, and assign Putty’s .msi package to deploy.
- Edit "Deplow SW" > Click through the drop downs of Computer Configuration > Policies > Software Settings > Right click Software installation > New > Package > Navigate to the file share path > Select the PuTTY msi file

<img width="535" height="139" alt="Screen Shot 2026-03-01 at 2 32 54 PM" src="https://github.com/user-attachments/assets/ba8683f6-35a0-4f14-86f9-ecba9ea5a0bb" />

---
### Event Logs
- With the new GPO setting, run `gpupdate /force` on WKS01, and then allow the restart when prompted. Log on WKS01 under your regular named account and the new GPO should have installed Putty.
- To prove that the update went through via a GPO SW Deployment, examine log events:
  - Event Viewer > Windows logs > System > Filter Current Log. In this filter: Event level = Information, Event Sources = Application Management Group Policy
- This search filter yielded three logs for this SW Deploymeny: assignment, install, and completion. Since we want to only see the install log, edit the filter after to include the event ID for “The install of application PuTTY release 0.80 (64-bit) from policy Deploy SW succeeded” on WKS01, which was 302 in this case.

<img width="642" height="398" alt="Screen Shot 2026-03-01 at 2 44 30 PM" src="https://github.com/user-attachments/assets/00ab22a0-c3a8-439f-8fc9-cb3e21e3c95e" />

- The same log information can be displayed via PowerShell using the event ID of 302:

`Get-EventLog -LogName System -InstanceID 302`

<img width="803" height="265" alt="Screen Shot 2026-03-01 at 2 49 22 PM" src="https://github.com/user-attachments/assets/4a777f01-6133-491c-9efb-8cca97a4f7b9" />

---
## Creating, Deleting, and moving OU's on Windows Server via Powershell

### Creating an OU 

- To create a new Organizational Unit, use `New-ADOrganizationalUnit`

Example:
~~~
New-ADOrganizationalUnit -Name "Software" -Path "DC=miller,DC=local"
~~~

- Key Points:
  - `-Name` → Name of the OU
  - `-Path` → Distinguished Name (DN) of the parent container
  - `-ProtectedFromAccidentalDeletion` → Optional safeguard

Example with protection enabled:
~~~
New-ADOrganizationalUnit -Name "HR" -Path "DC=company,DC=local" -ProtectedFromAccidentalDeletion $true
~~~

---
### Moving an OU
- To move an OU to another parent container, use `Move-ADObject`

Example:
~~~
Move-ADObject -Identity "OU=Software,DC=miller,DC=local" -TargetPath "OU=Hardware,DC=miller,DC=local"
~~~

- Key Points:
  - `-Identity` → Distinguished Name of the OU being moved
  - `-TargetPath` → Distinguished Name of the new parent OU
  - Make sure no conflicting names exist in the destination container before executing

---
### Deleting an OU
- To delete an OU, use `Remove-ADOrganizationalUnit`
- If protection is enabled, you must disable it first.

Step 1: Disable protection (if necessary):
~~~
Set-ADOrganizationalUnit -Identity "OU=Software,DC=miller,DC=local" -ProtectedFromAccidentalDeletion $false
~~~

Step 2: Remove the OU:
~~~
Remove-ADOrganizationalUnit -Identity "OU=Software,DC=miller,DC=local"
~~~

To skip confirmation:
~~~
Remove-ADOrganizationalUnit -Identity "OU=Software,DC=miller,DC=local" -Confirm:$false
~~~

---
### Searching event logs

- To search for event logs via PowerShell, use`Get-WinEvent`

To view recent entries from a specific log:
~~~
Get-WinEvent -LogName System -MaxEvents 20
~~~

To filter by a specific Event ID (such as failed logins – 4625):
~~~
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4625}
~~~

To filter for level events:
~~~
Get-WinEvent -FilterHashtable @{LogName='System'; Level=4}
~~~
- Common Level Values:
  - 1 = Critical
  - 2 = Error
  - 3 = Warning
  - 4 = Information

To filter by date range:
~~~
Get-WinEvent -FilterHashtable @{LogName='System'; StartTime=(Get-Date).AddDays(-1)}
~~~
- This example retrieves System log events from the last 24 hours.