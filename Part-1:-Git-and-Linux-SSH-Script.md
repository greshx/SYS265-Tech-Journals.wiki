# Part 1: GIT

Git and GitHub are tools for saving and managing code. Git lets you download code from GitHub to your computer and upload any changes you make to the code back to GitHub.

---
## Install git on docker01
~~~
sudo apt install git 
~~~

---
## Clone SYS265 github repository to docker01
~~~
git clone https://github.com/greshx/SYS265-Tech-Journals
~~~
- git clone copies the repository to the current working directory

---
## Create Personal Access Token / Authenticate with Github CLI
Git no longer uses passwords for cloning and pushing github changes. Instead, try setting up a personal access token.
  - Go to the settings of your user in GitHub
  - Go to Developer Settings
  - Generate new Personal Access token (classic)
  - Save token and copy it down somewhere safe

Now set up proper credentials on your machine for git pushes:
~~~
sudo apt install gh
gh auth login
gh auth setup-git
~~~

---
## Create a directory structure
~~~
cd /SYS265-Tech-Journals
touch 50-cloud-init.yaml
touch cloud.cfg
touch docker-compose.yml
touch docker.txt
touch hosts
echo "docker01 configuration" >> README.md
git add .
~~~

<img width="411" height="27" alt="Screen Shot 2026-02-12 at 2 22 15 PM" src="https://github.com/user-attachments/assets/58ca1756-256c-4c2f-b7a2-f12a2e6d07a6" />

---
## Add, commit and push
- Run the `git status` command to see pending changes to the repository:

<img width="382" height="141" alt="Screen Shot 2026-02-12 at 2 30 12 PM" src="https://github.com/user-attachments/assets/5a4f3d52-9c64-4328-8694-5310a266c2ac" />

- Replace the example username and email with your own:
~~~
git config user.email greshx@myemail.com
git config user.name greshx
git commit -m "added a readme"
git push
~~~

---
## Git Clone
Once pushed, you can always recover files deleted locally by doing a Git checkout.  Delete the README.md file from the local repo on docker01. The "." in git checkout recovers the last file removed.

<img width="534" height="175" alt="Screen Shot 2026-02-12 at 4 57 48 PM" src="https://github.com/user-attachments/assets/f7abdf34-6ca9-4daf-aed1-469fa5ddc3e6" />

---
## Git on windows
Install the 64-bit version of Git on mgmt01 using defaults:

<img width="428" height="370" alt="Screen Shot 2026-02-13 at 7 21 55 PM" src="https://github.com/user-attachments/assets/66aa9dfa-c94b-499d-b534-706577bafd4a" />

---
## Clone your repo on mgmt01
- Clone your repo in much the same way as you did on docker01:

<img width="419" height="266" alt="Screen Shot 2026-02-15 at 1 00 42 PM" src="https://github.com/user-attachments/assets/f5ecf128-a496-482c-beb1-cc1c0bb33730" />

~~~
cd ~/desktop/SYS265-Tech-Journals
mkdir mgmt01
cd mgmt01
hostname > README.md
(can also be done with: echo $(hostname) >> README.md)
git add .
git commit -m "added a readme"
git push
~~~
- Windows git assumes a username and email

---
## Git pull
Now the local repository on docker01 is out of sync with the online version because of the push from mgmt01 that is not reflected in the local repo on docker01. To fix it, we just do a git pull on the unupdated machine (docker01).
~~~
git pull
~~~

<img width="423" height="218" alt="Screen Shot 2026-02-15 at 1 52 43 PM" src="https://github.com/user-attachments/assets/7dc6854f-febd-4813-8356-22b20f00e9c9" />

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

https://github.com/greshx/SYS265-Tech-Journals/blob/main/linux/centos7/secure-ssh.sh