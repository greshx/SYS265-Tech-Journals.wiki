Lab Objectives:
- Create Root + Sub CAs
- Create custom cert templates
- Deploy custom cert templates for auto enrollment via GPO

---
## Installing a CA

Add AD CS role on ad01 through mgmt01:
- Manage > Add Roles and Features > Select Active Directory Certificate Services > Select Certification Authority + Certification Authority Web Enrollment > Install

<img width="585" height="270" alt="Screen Shot 2026-03-20 at 6 37 29 PM" src="https://github.com/user-attachments/assets/e7e4f3f9-8123-4f62-bf41-abd2a4b50080" />

#
Add -adm account to Enterprise Admins:
- Tools > Active directory Users and Computers > expand domain > expand users > right click -adm account > properties > Member Of > Add > write "Enterprise Admins" > Check Names (Make sure it underlines) > OK > Apply > OK

<img width="582" height="418" alt="Screen Shot 2026-03-19 at 3 14 02 PM" src="https://github.com/user-attachments/assets/371998bd-389b-42fc-a18f-7cd1f231de53" />

#
Configure CS:
- AD CS > click yellow banner > click configure active directory certificate services > change credentials > add -adm account > Next > Select Certification Authority > Select Enterprise CA > Root CA > Create New Private Key > Cryptography (SHA512 + key length=4096) > keep common name > validity period = 7 years. 

<img width="933" height="464" alt="Screen Shot 2026-03-19 at 3 13 03 PM" src="https://github.com/user-attachments/assets/660d8701-17af-4d20-9ef3-9e595a36333b" />

#
Add Certification Authority Management Tools feature on mgmt01:
- Manage > Add Roles and Features > Remote Server Administration Tools > Role Administration Tools > AD CS Tools > Certification Authority Management Tools > Install

<img width="592" height="424" alt="Screen Shot 2026-03-19 at 3 28 58 PM" src="https://github.com/user-attachments/assets/4c3af2bd-f428-41bb-949f-1da3cd97bcca" />

#
- mgmt01 > tools > Certificate Authority.
- If you get an error, click through it to open the page anyway > Action > Retarget Cert Authority > check Another Computer > browser to Ad01 > Finish

#
- mgmt01 > tools > certificate authority > click certificate #0 > View > Details > Copy To File

<img width="734" height="360" alt="Screen Shot 2026-03-20 at 5 54 26 PM" src="https://github.com/user-attachments/assets/c950d5d6-8dac-4188-87c3-fadbcc71b39d" />

- choose `DER encoded binary X.509 (.CER)`
- copy the file to a shared folder. You should have made one in a previous lab. In my case it is C:\Shares\Software\rootCA.cer

<img width="604" height="164" alt="Screen Shot 2026-03-20 at 6 16 17 PM" src="https://github.com/user-attachments/assets/304ff7c9-bb07-43c5-a967-a8fcb4f355bd" />

---
## Installing a Sub-ordinate CA

- Server Manager > click the Flag/Notification > click Configure Active Directory Certificate Services
