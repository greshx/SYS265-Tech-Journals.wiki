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

Now we need to install CA services on mgmt01 as well.
- Add roles and features > mgmt01 > roles > select Active Directory Certificate Services > next > next > select Certification Authority Web Enrollment > Install

#
- Upper right, click the yellow flag > configure active directory certificate services for mgmt01 > use -adm account > Add Certification Authority and Certification Authority Web Enrollment roles > enterprise CA > subordinate CA > create new private key > Hash: sha512, Key Length: 4096 > next > click send a certificate request to a parent CA, then select ad01's CA

<img width="573" height="419" alt="Screen Shot 2026-03-20 at 7 08 17 PM" src="https://github.com/user-attachments/assets/0b31fd3f-be3a-4229-b28a-2da223850ef1" />

<img width="564" height="389" alt="Screen Shot 2026-03-20 at 7 11 47 PM" src="https://github.com/user-attachments/assets/b7c38a16-5a5c-448d-95fe-7e619858bde7" />

---
## Configuring Certs

Duplicate the User template:
  - mgmt01 > tools > Certification Authority > expand CA > right click certificate templates > manage > find/right click User > duplicate template.
- Rename the template:
  - A new properties window will pop up, In the general tab change the name to Champ Lab User.
- Remove email references from Subject Name:
  - In the Subject Name tab, remove/uncheck any email reference if present.
- Add Smart Card Logon to Application Policies:
  - Extensions tab > Application Policies > Edit > Add > Smart Card Logon
- Set Security permissions for autoenrollment:
  - Security tab > Authenticated Users > Allow `Read`, `Enroll`, `Autoenroll`
- Click OK to save the Template.
#
Issue the new template from the Sub-CA:
  - Go back to the Certification Authority console
  - right-click Certificate Templates > new > Certificate Template to Issue
  - Select Champ Lab User > OK
#
Create the GPO for autoenrollment:
  - Server Manager > Tools > Group Policy Management
  - Forest > Domains > right click miller.local > click create a GPO in this domain > name it Champ Lab Users > OK
  - Right-click the new Champ Lab Users GPO > Click Edit
  - User Configuration > Policies > Windows Settings > Security Settings > Public Key Policies > double click Certificate Services Client - Auto-Enrollment
  - Set it to enabled > check options to renew and update > Apply > OK
 #
Force policy update on wks01:
- Open an administrator powershell on wks01, run `gpupdate /force`
- Next, run `gpresult /r`
- Under 'applied policy objects' you should see Champ Lab Users.

<img width="247" height="55" alt="Screen Shot 2026-03-20 at 9 39 18 PM" src="https://github.com/user-attachments/assets/79dad793-c5fa-41bd-a5e0-7b0b656e32a5" />

- Press win + r > certmgr.msc > Personal > Certificates
- You should see your user certificate

<img width="723" height="272" alt="Screen Shot 2026-03-20 at 9 44 41 PM" src="https://github.com/user-attachments/assets/c8206f76-5b66-4697-ad8f-52dff4e9dbe9" />

---
## Windows Admin Center

Install Windows Admin Center on mgmt01:
- Browse to the download page on microsoft edge. Download.
- Run the installer wizard > Choose Express setup > Generate self signed certificate > Disable updates > Install
- After it finishes, it should open a web page automatically, if it doesn't, browse to https://mgmt01-miller.miller.local
- Log in with your admin account. You may have to add your domain first followed by a slash.
  - E.G. USERNAME = miller.local\miller.manly-adm
- Click Add > Add manually > Server > search for ad01-miller > Add
- Add > Add manually > Windows PCs > Search for wks01-miller > Add

You should now see all 3 domain hosts on your dashboard:

<img width="610" height="234" alt="Screen Shot 2026-03-21 at 1 15 43 AM" src="https://github.com/user-attachments/assets/648b2f91-a445-4df1-bb6a-bbdb5eb862c3" />

#
Install the AD and DNS extensions:
- Click the Settings gear in the lower-left area > Find Extensions > Open Available extensions
- Select DNS > Install
- Select Active Directory > Install
- Open Installed Extensions > Uninstall cluster manager and all the azure tools.
#
View DNS in WAC:
- Now go back to All connections and click ad01.
- In the left-hand tools list, click DNS > Open Forward lookup zones