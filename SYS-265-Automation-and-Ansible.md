Automation With Ansible (Rocky Linux)

Given 3 new boxes... one Ubuntu (Controller) and 2 Centos (ansible1 and 2)
Create the following accounts:

Controller - named sudo user (nicholas), and another sudo user titled deployed
Ansible1 and Ansible2 - sudo user named deployer; ALL DEPLOYER PASSWORDS SHOULD BE THE SAME
All three deployer accounts need to have sudo privileges. 

Configure statically, and add DNS records to AD for all 3 boxes. 

SSH should work between controller and mgmt/windows device, and controller should be able to resolve DNS, and nslookup the AD

Installing Ansible: 
- sudo apt install ansible sshpass python-paramiko

- ansible --version (check if ansible successfully installed)

ON ALL SYSTEMS

Create a /etc/sudoers.d/sys265 file and enter this line

- deployer (8 spaces) ALL=(ALL) (8 spaces) NOPASSWD: ALL

As deployer user on Controller:

Create an RSA keypair WITH a passphrase protected private key. 
Using ssh-copy-id, add deployers@controllers public key to both accounts on ansible1 and ansible2

Passwordless ssh login into ansible1 and ansible2 should be available

On controller, from the /home/deployer directory
- mkdir -p ansible/roles
- cd ansible/
- echo ansible1-nicholas >> inventory.txt

This creates a directory hierarchy and inventory.txt file in which our hosts reside. 

Cat inventory.txt and make sure only two lines exist in that file; ansible1 and ansible2

Run an ansible ping to test connectivity with ansible1 and ansible2; both ansible1 and ansible2 should be successful

Inventory.txt (hosts) can be organized by type rather than name. To do this, use brackets [] to encase your group name above the host itself

[webmin]
ansible2-nicholas

This will add ansible2 only to the webmin group, therefore every host in a group can be selected at once, or in this case, just ansible2 will be affected

Ansible-Galaxy

Simple Administration Tool
- ansible-galaxy install semuadmin.webmin -p roles/

Installs semuadmin.webmin and stores the installation in the roles directory

Creating A Playbook:

In the same directory that the installed semuadmin.webmin is in, create a webmin.yml file that will serve as our playbook. Since we are using Rocky instead of RedHat, we will have to configure /roles/semuadmin.webmin/tasks/webmin.yml file. Replace any os_families properties = RedHat to = Rocky. 

Execute the playbook (from ansible directory)
- ansible-playbook -i inventory.txt roles/webmin.yml


