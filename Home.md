Welcome to the apache2-cgi-d wiki!


#### Before we begin: Do you have Apache2 Web Server installed?
Most of the time Apache2 package is **only included** and **not installed** in the modern operating system.  
To install Apache2 web server, you have to open **Terminal** and run this command: `sudo apt install apache2`

#### Before we begin: Have you enabled CGI Module in your Apache2 Web Server?


What I did noticed as well, **freshly installed** Apache2 Web Server did not come with an enabled CGI Module.  
To enable Apache CGI Module, you have to open **Terminal** and run these commands: 
```
sudo a2enmod cgi
sudo service apache2 restart
```



### Further prerequisites
It is expected that you have **already installed D language compiler**.  
However, if you do not have it on your system. You can quickly and easily download and install it by visiting

#### Installing 