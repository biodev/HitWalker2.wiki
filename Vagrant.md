##Using Vagrant to setup a HitWalker2 virtual machine

####Mac/Linux

#####Default Requirements utilized by the Virtual Machine
* 4 CPUs
* 16 GB RAM

1. Install [Vagrant](http://docs.vagrantup.com/v2/installation/index.html)

2. Create a new folder and place at least the following in it:

  * The HitWalker2 codebase e.g. `git clone https://github.com/biodev/HitWalker2`
  * A Vagranfile `cp HitWalker2/Vagrantfile .`
  * A Neo4j distribution, currently should be 2.1.8 from [here](http://neo4j.com/download/other-releases/)
  * The base Neo4j database, e.g. for human: TODO

3. Setup Vagrant as follows:

```
vagrant up --no-provision
vagrant provision --provision-with basic
vagrant provision --provision-with neo4j
   
``` 
Optionally, if you wish to build PDF vignettes such as the CCLE Sweave document you can use the additional provisioner:

```
vagrant provision --provision-with sweave
```

Next SSH into the virtual machine and complete the setup:

```
vagrant ssh
cd HitWalker2
python manage.py syncdb
```
Make sure to add an admin account at this point by following the prompts.

To access the Virtual Machine via the web from the host take note of the VM's IP address
via `ifconfig`.

From the host open up a browser (preferably Firefox) and go to http://{your IP}/HitWalker2.  You can then login via your admin account.

**You are now ready to add your own data**

####Troubleshooting

1. For Macs, if there is a conflicting DHCP error message exists you may need to use: 

```VBoxManage dhcpserver remove --netname HostInterfaceNetworking-vboxnet0```




