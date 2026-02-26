## Overview
AD (Active Directory) Group Policy & SW (Software) Deployment. Setup a GPO (Group Policy Object) and deploy Application.

---
## Prepare an OU, user & workstation
-  Set the AD stage to deploy a software package with the "Test OU" folder. Additionally, move the miller.manly user and wks01-miller to that new OU:

<img width="368" height="225" alt="Screen Shot 2026-02-26 at 1 16 20 PM" src="https://github.com/user-attachments/assets/688a8751-3c33-412e-9bc2-aa4587be3aba" />

> For easier deletion, uncheck the "protection from accidental deletion" choice when creating the new OU folder

---
For some fun… use Powershell on AD01 via MGMT01 to figure out how to create another OU called “Software Deploy”, move WKS01 and your regular named account into it, and then delete the Test OU.

- To open PowerShell on a managed server, right-click on the server name in server manager and choose Windows PowerShell.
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

On MGMT01, download the current Putty x64-bit Windows Installer Package.

<img width="493" height="177" alt="Screen Shot 2026-02-26 at 2 05 36 PM" src="https://github.com/user-attachments/assets/63ac752e-0d04-4f45-8a14-2b78a198c48f" />

Next, create a Share on MGMT01 named ‘Software’ and place Putty’s .msi in it, so users and computers (via GPO) can access & install it:

- First, fix the features on MGMT01:
  - Server Manager > All servers > Right Click MGMT > Add Roles and Features

<img width="233" height="255" alt="Screen Shot 2026-02-26 at 2 07 40 PM" src="https://github.com/user-attachments/assets/bd03dad1-0ca5-4d9d-b350-fc09690b5669" />

- Select the roles above and finish the installation to update mgmt01-miller for use as a as a share location.
- Server Manager > File and Storage Services > Shares > Tasks > New Share > Choose the SMB Quick Share Option > Choose the MGMT server > Name = Software

<img width="369" height="330" alt="Screen Shot 2026-02-26 at 2 25 38 PM" src="https://github.com/user-attachments/assets/08820336-5302-4d39-8296-8cadb0b04289" />

