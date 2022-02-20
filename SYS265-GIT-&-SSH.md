# GIT cloning,pushing,pulling and general uses 





Git has many uses across multiple Operating systems. 
You can create directories and files in the cmd then push to GitHub.
You can create files in GitHub and pull them to the cmd as well. 

**A bullet point should be typed into the cmd** 
(although durectories and users will be different so read carfully)

**Installing Git: UBUNTU**

* sudo apt install git-all

To pull/clone a git repo:

* git clone https://github.com/username/repo

To Push a repo to GitHub

go into directory you want to push

* git add .

* git status (look for modified or committed changes)

* git config user.email emaail@gmail.com

* git config user.name github username 

* git commit -m "push description"

**Recover deleted local files: **


* git checkout . 



**Installing Git: Windows **
download/install 64bit of Git
use default settings

open Git Bash
To pull/clone a git repo

* git clone https://github.com/username/repo



**Installing Git: Centos7**

* sudo yum update
* sudo yum install git-all 

# SSH passwordless user creation
**How to Create RSA keypair: Centos7**

cd into /linux/public-keys directory

* ssh-keygen -t rsa -C "where to store it"

The created key can be pushed to github
Any User with user associated private key can login without a password.

_**Create RSA Key Login User: ubuntu**_

This can be used in an ssh session, where anyone with the username could login without a password

_useradd -m -d /home/"user directory (nicholas)" -s /bin/bash "User131"

Create .ssh directory on User131

Create an authorized_keys file in the .ssh directory

Copy the your private key into the /home/User131/.ssh/authorized_keys file

Use Following Commands for User privileges: 

- sudo chmod 700 /home/User131/.ssh
- sudo chmod 600 /home/User131/.ssh/authorized_keys
- sudo chwon -R User131:User131 /home/User131/.ssh

On Ubuntu has _PermitRootLogin_ set to disabled by default

On Centos7 the _PermitRootLogin _must be manually set to disabled 

Passwordless login for that user should now be accessible. 







 


