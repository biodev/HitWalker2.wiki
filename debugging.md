### Debugging/testing a HitWalker2 Vagrant installation (Linux/Mac)

Make sure to provision Vagrant using the `testing` provisioner `vagrant provision --provision-with testing`

#### Debugging

- To run HitWalker2 in debugging mode go to the directory containing your Vagrant file and type `vagrant ssh`.
- Go to the toplevel HitWalker2 directory `cd ~/HitWalker2`
- Type `python manage.py runserver`.  

As both `Gunicorn` and the `Django` developement server use port 8000 you should then be able to navigate to `http:/{vagrant-ip}/HitWalker2/` in your browser as usual. 

Output from from Python will be displayed on the console and you can interact with the various Python and web files using an appropriate editor.  RStudio server is installed by default and can work with Python file in addition to R files.

#### Testing
To run the bundled tests or your own you will need:

1. The `HW2Config` object used to create your Neo4j database saved in the `hw2_config.RData` file in your vagrant directory.
2. An optional R script containing definitions for `findHits` for any custom classes defined as part of your installation.  See `?findHits` in the `hwhelper`  R package for more details.
3. A standalone (selenium server)[http://docs.seleniumhq.org/download/] running on your host machine 
 - e.g. `java -jar selenium-server-standalone-2.46.0.jar`
4. The Firefox web browser installed on your host machine.

Testing can be performed using your current configuration files by running `python manage.py test network` inside the top-level folder of your Hitwalker2 distribution. 