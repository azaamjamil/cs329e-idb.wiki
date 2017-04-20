This section describes how we initially set up our website using GitHub Pages. We created a new GitHub repository on the account of a member of our group, and named it azaamjamil.github.io. We then cloned the repository and began working on separate branches.

We also used NameCheap to obtain our URL, offtheglass.me. In order to have the URL redirect to our GitHub repository, we created the CNAME file, and updated the settings and IP addresses on our NameCheap account.
The CNAME file contains the following line of code. 

![](https://github.com/azaamjamil/azaamjamil.github.io/blob/master/static/images/cname_code.png)

The NameCheap settings were updated to the following

![](https://github.com/azaamjamil/azaamjamil.github.io/blob/master/static/images/updated_settings.png?raw=true)

Most recently, we have updated our site to use Digital Ocean for hosting. We began by creating an account on digitalocean.com. We then created a Droplet and used ssh to log in. After logging in, we updated and installed Apache, as well as the Web Server Gateway Interface (WSGI). We used the following line of code to enable mod_wsgi:

![](https://github.com/azaamjamil/cs329e-idb/blob/master/static/images/wgsi.PNG?raw=true)

The next step was for us to implement Flask by creating a python file, importing Flask, and using Python to run our html pages. We then used the following lines of code to set up a virtual environment:

![](https://github.com/azaamjamil/cs329e-idb/blob/master/static/images/venv.PNG?raw=true)

We proceeded to ensure that the virtual environment was functional. We tested this using python app.py, and entering the URL http://127.0.0.1:5000/ to confirm that our website would run. After testing, we added the __init__.py file to change our main folder to a module. 

The next step was to configure a new virtual host. We used our site’s domain name in order to configure the virtual host. After closing the Droplet terminal, we enabled the virtual host, and then moved forward with the creation of the app.wgsi file.  After restarting Apache, we activated the virtual environment, running python app.py&. 

It didn’t work initially, but after appropriately updating Apache, killing the current processes, and restarting the app.py& web application, we were successfully able to host on Digital Ocean.

The final remaining step was to update the settings on Namecheap to make our URL compatible with Digital Ocean. The following screenshot represents our updated settings:

![](https://github.com/azaamjamil/cs329e-idb/blob/master/static/images/namecheap.png?raw=true)