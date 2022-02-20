
# Overview

Version control systems are prevalent in today's IT environments. Being able to reliably transfer data across systems and users is becoming more and ore important each day. A firm knowledge of how to store different iterations of critical configurations and source code is therefore important. Using GitHub, This lab provides the insight on how to manage GitHub files and repositories in coordination with many different systems. 

***NOTE*** : Sensitive information such as passwords, SSH Private Keys are frequently exposed by inattentive repository owners. Anything other than sample, non-production passwords should not be used or documented.  Private keys should also be left out of even private repositories.

This Lab also provides insight on how to create a password-less SSH user in which a device using SSH can access the user account with no password needed. This process is scripted in this example, although can easily be done step by step using commands very similar to here. 





# GIT and SSH 





Git has many uses across multiple Operating systems. 
You can create directories and files in the cmd then push to GitHub.
You can create files in GitHub and pull them to the cmd as well. 

**A bullet point should be typed into the cmd** 

**Parenthesis should be replaced with your own information**

# Installing Git (Windows, Ubuntu,Centos7)

**Installing Git: Windows**

download/install 64bit of Git

use default settings

open Git Bash
To pull/clone a git repo

* git clone https://github.com/username/repo


**Installing Git: UBUNTU**

* sudo apt install git-all



**Installing Git: Centos7**

* sudo yum update
* sudo yum install git-all 


### Git Cloning

Go into directory when you want the repository cloned

* git clone https://github.com/username/repo

The repository hat you cloned will be available in the directory of the user, and all files will be copied from online GitHub to the local machine user.

### Git Pushing

go into directory you want to push

* git add .

* git status (look for modified or committed changes)

* git config user.email (emaail@gmail.com)

* git config user.name (github username) 

* git commit -m (name for commitment)

### Recover deleted local files (Ubuntu)


* git checkout . 


# SSH passwordless user creation
**How to Create RSA keypair: Centos7**

cd into /linux/public-keys directory

* ssh-keygen -t rsa -C "where to store it"

The created key can be pushed to github
Any User with user associated private key can login without a password.

_**Create RSA Key Login User: ubuntu**_

This can be used in an SSH session, where anyone with the username could login without a password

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


This Lab worked through the cloning, pulling, and pushing off centos, windows, and ubuntu files to an online repository on GitHub. I also used a users private
key to give individual users the ability to be SSH'd into via no password necessary. 







 


