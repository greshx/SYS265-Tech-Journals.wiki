Simple lab for review over spring break: As reviewed in class, you will use AI to create your custom "Choose Your Own Adventure" learning exercise to explore and practice with Ansible. This learning methodology is rather effective, as you control various tech focuses and aspects. In this exercise, you will explore 3 topics from the course: System Administration, System Hardening, and AD DS GPO Hardening user and computer settings. 

---
## Initial Setup
Snapshot all the relevant VMs.

Edit your inventory.txt file.
Change whatever was in it so it looks like the following. We want to edit the file so it will follow along with our prompt, and add some variables that will be useful later on.

<img width="336" height="206" alt="Screen Shot 2026-03-16 at 1 32 38 PM" src="https://github.com/user-attachments/assets/80e7bf00-15ba-410c-b7fc-751ea7a36701" />


---
## Prompt

You can use the prompt given to you in the lab, but I found it useful to edit it slightly to better reflect the parameters of the assignment. I used ChatGPT as my engine. Attach a screenshot of your inventory.txt to the prompt.

> You are in a cybersecurity college course, and you want to create your own easy labs for self-learning and practice. Your environment consists of a Windows Server 2022 Core DC with AD DS and DNS named "ad01-miller", member Windows Server 2022 GUI used to manage services named "mgmt01-miller", member Windows 11 client named "wks01-miller", a stand alone Ubuntu server with Ansible installed named "controller-miller", and two stand alone Rocky OS servers in the Rocky ansible_os_family named "ansible01-miller" and "ansible02-miller" (both containing no services). You created an inventory file named inventory.txt (containing the text shown in the screenshot) to be used with Ansible containing accurate hostnames and tags [windows] over Windows hosts (mgmt01-miller + wks01-miller NOT ad01-miller! ad01-miller is not in inventory.txt) and [rocky] for Rocky hosts (ansible01 + ansible02). The only DNS Server contains 2 zones (a forward and reverse lookups) with the hosts' A and PTR records present. The network interfaces are correctly configured, would prefer to avoid iptables, avoid both BitLocker and installing massive updates due to bandwidth and time. Syntax might contain logical blocks, conditionals, debug, and error handling in playbooks, as needed. Using ansible-playbook with --check to test changes before applying is a preferred. Your objective is to create unique learning exercises. Specifically, please create and display 5 Ansible groupings (named "Group 01", etc) containing every commented syntax, logical steps with good summarizes. Each Group will contain random elements including: * 2 elements related to System Administration involving each server. * 2 elements related to System Hardening involving each server. * 3 elements in a AD DS GPO hardening user and computer settings for each Windows Domain joined host, without using Group Policy Management Console. Finally, you are about to start Spring Break this weekend, and while you do want to learn and explore, you also want to avoid excessively challenging exercises for any one group. These exercises should be simple and easy to verify. Next, create 3 separate yml files. 1 containing 2 elements related to System Administration involving each server. 1 containing 2 elements related to System Hardening involving each server. 1 containing 2 elements related to AD DS GPO hardening. At the end of each group, you pause and display a two second countdown, then continue to the next group. Display each file as you create it. After you create the files, assume they appear on controller-miller under the ansible working folder. Name the files admin.yml, hardening.yml, and gpo.yml. The ansible working folder is /home/deployer/ansible. Next, demonstrate how to check whether the syntax of the files is correct, how to test the playbooks before running them, and then how to run them. Next, demonstrate how to verify that each playbook successfully ran and configured its target machines.

---
## Installing Playbooks
To install the chosen playbooks on your system, I will assume you have used an AI engine in a browser outside of your system (e.g. on your  parent computers' browser). You can also use wks01 and use an AI engine inside your system to create your playbooks, in which case you can skip the first step of using pastebin since you can copy/paste directly from the browser to controller.

1. Once you have created your playbooks. Navigate to https://pastebin.com, paste your playbook into it and click Create New Paste.
<img width="787" height="786" alt="Screen Shot 2026-03-15 at 5 08 58 PM" src="https://github.com/user-attachments/assets/157039f9-d48b-4284-b9bc-8cb62d888acf" />

2. Open wks01, navigate to the pastebin link in a browser and copy the playbook code.

3. Open a command line.
~~~
ssh deployer@controller-miller
cd ~/ansible
sudo vi PLAYBOOK_NAME.yml
~~~

4. Paste the playbook code (ctrl+shift+v) into the file.

5. Repeat that process for the other 2 playbooks. You should end up with 3 files: admin.yml, hardening.yml, and gpo.yml.
<img width="553" height="48" alt="Screen Shot 2026-03-16 at 1 17 35 PM" src="https://github.com/user-attachments/assets/9cd02a01-cf16-46fd-9b33-42da96fe9dd8" />

---
## Running Playbooks

To ensure nothing breaks on your system, test your playbooks before actually running them. There are 2 commands you should run on each playbook before running them for real. --syntax-check and --check. --syntax-check will check the files and ensure the AI coded the playbooks correctly and nothing was lost in the copy/paste process. --check will attempt to do a dry run of the playbooks before actually making changes to your systems.

~~~
ansible-playbook -i inventory.txt admin.yml --syntax-check
ansible-playbook -i inventory.txt hardening.yml --syntax-check
ansible-playbook -i inventory.txt gpo.yml --syntax-check
~~~
You should see outputs like this:     
<img width="686" height="45" alt="Screen Shot 2026-03-16 at 1 43 34 PM" src="https://github.com/user-attachments/assets/773ef284-2c7e-49ee-bbe2-e46fb8dc9ade" />

~~~
ansible-playbook -i inventory.txt admin.yml --check
ansible-playbook -i inventory.txt hardening.yml --check
ansible-playbook -i inventory.txt gpo.yml --check
~~~
You should see each playbook testing relevant changes on your systems. You may need to add `-k` to the end of your commands if things did not work correctly. (e.g. `ansible-playbook -i inventory.txt admin.yml --check -k`)

If there are no errors, move on to the next step, actually running the playbooks for real. 

~~~
ansible-playbook -i inventory.txt admin.yml
ansible-playbook -i inventory.txt hardening.yml
ansible-playbook -i inventory.txt gpo.yml
~~~

You may need to add `-k` to the end of these commands too.

---
## Verifying Playbooks
This section will change depending on what your playbooks actually end up doing. Generally, you should be able to verify everything straight from the command line on your ansible controller through `ansible...` commands.
