Welcome to the mininet Juju Charm wiki!

To create a workbench for building Charms, the following tools are required:
* Juju and Juju Controller
* Charm Tools

# **Install Juju**

**For Ubuntu:**

Juju can be installed using PPA or Snap:

1. Recommended way (Juju Docs) to install juju is using **snap**.

    
    `sudo snap install juju --classic`

2. Using a **PPA** 

   ` sudo add-apt-repository -yu ppa:juju/stable`

    `sudo apt install juju`


## **Set up juju on local lxd**

**Add lxd to newgroup**

    sudo adduser $USER lxd
    newgrp lxd

**Create an lxd container**

Before using juju with lxd, it must be configured first to work with juju (please refer to https://docs.jujucharms.com for more details):

    sudo lxd init

A set of questions will be displayed, choose default settings by pressing ENTER except IPv6 settings because 
Juju doesn't currently support IPv6. 


    Do you want to configure a new storage pool (yes/no) [default=yes]?
    Name of the storage backend to use (dir or zfs) [default=dir]:
    Would you like LXD to be available over the network (yes/no) [default=no]?
    Do you want to configure the LXD bridge (yes/no) [default=yes]?


If you have enabled IPv6 settings as default, then you have to disable it.

Disable IPv6 via:

    sudo dpkg-reconfigure -p medium lxd

# **Install Charm Tools**

    sudo snap install charm --classic


# **Install Juju Controller**

Creating a controller on localhost

    juju bootstrap localhost lxd-local

After few minutes a local controller will be created and you can check it using the following

    juju controllers












