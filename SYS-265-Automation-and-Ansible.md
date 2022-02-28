# Automation With Ansible (Rocky Linux)

Given 3 new boxes... one Ubuntu (Controller) and 2 Centos (ansible1 and 2)

Create the following accounts:

Controller - named sudo user (nicholas), and another sudo user named **deployer**

Ansible1 and Ansible2 - sudo user named deployer; ALL DEPLOYER PASSWORDS SHOULD BE THE SAME

**All three deployer accounts need to have sudo privileges.**

Configure IP's statically using netplan for ubuntu and nmtui for centos, and add DNS records to AD for all 3 boxes. 

**SSH should work between controller and mgmt/windows device, and controller should be able to resolve DNS, and nslookup the AD**

## Installing Ansible: 
- sudo apt install ansible sshpass python-paramiko

- ansible --version (check if ansible successfully installed)

## Passwordless RSA Login/Root Login
**On all machines**, create a /etc/sudoers.d/sys265 file and enter this line

- deployer (8 spaces) ALL=(ALL) (8 spaces) NOPASSWD: ALL

As deployer user on Controller:

Create an RSA keypair WITH a passphrase protected private key. 
Using ssh-copy-id, add deployers@controllers public key to both accounts on ansible1 and ansible2

Passwordless ssh login into ansible1 and ansible2 should be available

## Ansible Directory Creation and HostFile setup

On controller, from the /home/deployer directory
- mkdir -p ansible/roles
- cd ansible/
- echo ansible1-nicholas >> inventory.txt

This creates a directory hierarchy and inventory.txt file in which our hosts reside. 

Cat inventory.txt and make sure only two lines exist in that file; ansible1 and ansible2

## Ansible HostFile and Pinging ##

Run an ansible ping to test connectivity with ansible1 and ansible2; both ansible1 and ansible2 should be successful. This is to ensure DNS is being resolved. 

Inventory.txt (hosts) can be organized by type rather than name. To do this, use brackets [] to encase your group name above the host itself

**EXAMPLE**
[webmin]
ansible2-nicholas


This will add ansible2 only to the webmin group, therefore every host in a group can be selected at once, or in this case, just ansible2 will be affected

## Ansible-Galaxy

Simple Administration Tool Installation
- ansible-galaxy install semuadmin.webmin -p roles/

This installs semuadmin.webmin and stores the installation in the **/roles** directory

## Creating The Playbook:

In the **same directory** that the installed semuadmin.webmin is in, create a webmin.yml file that will serve as our playbook. **Since we are using Rocky instead of RedHat, we will have to configure /roles/semuadmin.webmin/tasks/webmin.yml file. Replace any os_families properties = RedHat to = Rocky. **

Execute the playbook **(from ansible directory)**
- ansible-playbook -i inventory.txt roles/webmin.yml

Playbook run should end with a **Reboot machine** Task

Webmin should now be accessible from a bridged browser (or host that you ssh from, in this case mgmt01 or wks01)

## Testing Webmin

In a browser, browse to ansible2-nicholas.nicholas.local:10000 (Webmin uses default port 10000)
Make sure the firewall rules are updated to allow port 10000

Log in to the Webmin interface with **root** and ansible2's **default root password** (In this case Ch@mpl@1n!22)

Once logged in, a small system information chart should be on the dashboard with CPU, real memory, virtual memory, and local disk space.

A different galaxy role can be deployed to ansible1. Another ansible-galaxy can be installed, and a playbook can be set up to deploy these roles on different boxes under different groups. 

## Using Windows with ansible (mgmt and wks)

**All windows machines should individually have OpenSSH server installed. **
If not, the following commands ran from an administrative PowerShell prompt will do so now

- Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
- Start-Service sshd
- Set-Service -Name sshd -StartupType 'Automatic'

**In the same administrative prompt**, run these commands to change the default SSH shell to PowerShell. 

- Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
- New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

SSH'ing from centos/ubuntu into an mgmg powershell promt should now be possible 
- ssh nicholas.jones-adm@nicholas.local@mgmt01-nicholas

This is in the form of ssh (username)@(domain)@(hostname)

the host file (inventory.txt) can be edited to add mgmt01-nicholas under the windows group. 

A windows ping should be possible now using SSH
- ansible windows -i inventory.txt -m win_ping -u nicholas.jones-adm@nicholas.local --ask-pass

This should return a successful ping and pong 

wks01 should also now be added to the host file under the windows group with mgmt01

Re-running the win_ping on the windows group machines will now generate an error "using a SSH password instead of a key is not possible..."

This can be fixed by creating a ansible.cfg file in the ansible directory with the following lines...
These lines ignore unknown hosts on the current machine, therefore wks01 being "unknown" allows ssh to pass 

[defaults]
host_key_checking = false

Rerunning the ansible win ping on the windows group of the host file... both mgmt and wks should ping and pong 

## Software Deployment Using win_chocolatey 

**Bear in mind, the public chocolatey servers rate limit connections.  If you get a failure, take a break, go for a 5 mile run, come back and try again.  Don't just repeat over and over, as you will make them mad.**

create a new playbook in the **/ansible/roles** directory named **windows_software.yml**

This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called win_chocolatey which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

Run the playbook using this command
- ansible-playbook -i inventory.txt roles/windows_software.yml -u nicholas.jones-adm@nicholas.local --ask-pass

## Add notepad++ to the playbook and installation: 
Edit the playbook as followss:

A successful playbook run and installation should have notepad++, 7zip, and firefox installed on all the hosts specified (in this case mgmt and wks)







