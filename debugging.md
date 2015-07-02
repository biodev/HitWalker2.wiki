### Tips on debugging/testing a HitWalker2 Vagrant installation (Linux/Mac)

1. Get HitWalker2 `git clone https://github.com/biodev/HitWalker2.git`
2. Get Configuration files from Vagrant
 ```
 ssh vagrant
 cp /home/vagrant/HitWalker2/network/c[uo]*.py /vagrant/
 exit
 cp c[uo]*.py /path/to/HitWalker2/network/
 ```
3. Modify the configuration files to use the Vagrant Neo4j database
 - Change the line in config.py `cypher_session="http://{vagrant-ip}:7474"`
 - From Vagrant may need to allow outside access to Neo4j database (it's at `/opt/neo4j-*`)
   - Alternatively you can copy the Neo4j installation to your local machine similar to above.

4. Deploy HitWalker2 on local machine
```
cd /path/to/HitWalker2
sudo python manage.py collectstatic
sudo python manage.py syncdb
```
Make sure `/var/www/hitwalker2_inst/` has appropriate permissions.

#### Debugging
To run HitWalker2 in debugging mode use `python manage.py runserver`.  You should then
be able to navigate to `http://127.0.0.1:8000/HitWalker2/` in your browser.

#### Testing
To run the bundled tests or to create your own you will need:

- python selenium `sudo pip install selenium`
- python Rserve interface `sudo pip install pyRserve`
- R Rserve package `Rscript -e 'install.packages("Rserve")'`
- R hwhelper package (from HitWalker2/populate/) `R CMD INSTALL hwhelper` 
- Firefox and/or Chrome browsers
  - If using Chrome you will also need the [chromedriver](https://selenium-python.readthedocs.org/faq.html#how-to-use-chromedriver)
- In `network/config.py` you need to specify:
  - `test_methods_path`-- Path to R script containing methods used for testing.
    - See `populate/ccle_test_methods.R`
  - `hw_config_path`-- Path to RData object containing the HitWalker2 Configuration object.
  - `chrome_driver_path`-- Path to the chromedriver, if set to `None` will use Firefox. 

Make sure Neo4j and Rserve are running.

Testing can be performed using your current configuration files by running `python manage.py test network` inside the Hitwalker2 distribution. 