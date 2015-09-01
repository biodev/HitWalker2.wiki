Namespacing **will** be supported (v1.1) to allow multiple instances to be deployed on a single server.

For instance to create a CCLE instance e.g. http://server.name/HitWalker2/ccle do the following in your
Vagrant directory:

```
vagrant up
vagrant provision --provision-with patch
vagrant ssh -c 'cd ~/HitWalker2;sudo python change_type.py ccle;sudo chown -R vagrant:vagrant /var/www;'
vagrant reload
```

