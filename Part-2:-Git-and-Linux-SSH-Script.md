# Part 2: Hardening SSH

---
## web01 setup

On web01:
~~~
sudo yum install git
sudo git clone https://greshx:PERSONAL_ACCESS_TOKEN@github.com/greshx/SYS265-Tech-Journals
~~~
 - Setup a new linux directory and subdirectories:

<img width="285" height="197" alt="Screen Shot 2026-02-15 at 3 22 51 PM" src="https://github.com/user-attachments/assets/aafa9c33-c973-444d-9ba5-a806294f6f8a" />

- Create a shell script placeholder:

<img width="415" height="113" alt="Screen Shot 2026-02-15 at 4 13 23 PM" src="https://github.com/user-attachments/assets/b9c12f3c-c3c2-4dee-a7f8-62e074043fa5" />

- Push changes to github:
~~~
sudo sudo git add .
sudo git config user.email greshx@myemail.com
sudo git config user.name greshx
sudo git commit -m "added new linux directories and secure-ssh.sh script placeholder"
git push
~~~
- If this git push doesn't work, make sure that your personal account owns the files in the repository, not root:
~~~
whoami
ls -ld /SYS265-Tech-Journals
~~~
If these commands do not match, edit ownership of the repository to your personal user:
~~~
sudo chown -R $(whoami):$(whoami) /SYS265-Tech-Journals
~~~

---
## RSA Keypair
Create an RSA Keypair on web01, with no passphrase required. Copy the PUBLIC key to the local repo, see the last two lines. Do not use sudo when generating the key.
~~~
cd ~/SYS265-Tech-Journals/linux/public-keys
ssh-keygen -t rsa -C "sys265"
sudo cp ~/.ssh/id_rsa.pub .
~~~

Now add, commit and push your web01 modifications. 
 
<img width="631" height="259" alt="Screen Shot 2026-02-15 at 6 56 44 PM" src="https://github.com/user-attachments/assets/a41bf873-57f4-4815-83f1-ac18c2a8c4e1" />

---
## Hardening SSH
- On docker01, `git pull` to synchronize your repo.
The following code shows the manual creation of a user that can only login via RSA Private Key:
~~~
sudo useradd -m -d /home/sys265 -s /bin/bash sys265
sudo mkdir /home/sys265/.ssh
sudo cp ~/SYS265-Tech-Journals/linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys
sudo chmod 700 /home/sys265/.ssh
sudo chmod 600 /home/sys265/.ssh/authorized_keys
sudo chown -R sys265:sys265 /home/sys265/.ssh
~~~
Now test your manual configuration web01 -> docker01:

<img width="397" height="366" alt="Screen Shot 2026-02-16 at 12 59 58 AM" src="https://github.com/user-attachments/assets/4c7ca001-1835-4a06-ab42-e45258727da4" />

Let's automate creating authorized ssh users with a script. Modify your secure-ssh.sh script to do the following:

<img width="587" height="289" alt="Screen Shot 2026-02-16 at 1 31 54 AM" src="https://github.com/user-attachments/assets/85099633-148a-4097-addf-4836e97c3b95" />

Then test the script by showing the passwordless ssh login of a new account you create using the script from web01:

<img width="435" height="410" alt="Screen Shot 2026-02-16 at 1 33 34 AM" src="https://github.com/user-attachments/assets/10283306-506e-4bbe-a130-b05a526a745e" />

[secure-ssh.sh](https://github.com/greshx/SYS265-Tech-Journals/blob/main/linux/centos7/secure-ssh.sh)