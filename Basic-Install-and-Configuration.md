# Installation and Setup

We have tried to make the install extremely easy, though you will need some items in place before beginning.
+ Apache Server
+ MySQL or MariaDB Installed 
    + You need to have the appropriate user permissions and password to the database for the install to succeed. 
+ PHP 5 or greater
+ Git is highly recommended but not required.
+ NodeJS
+ NPM (Node Package Manager)

While we have been running and testing primarily on Linux based machines (servers), the application server should also run on Mac and Windows with Apache, MySql, PHP setup properly for those environments. 

### Install LAMP (instructions for Ubuntu based distro)

1. Open a terminal window.
2. If you are not running as the root user (which you really shouldn't be), then preface each command with _sudo as below:

    `sudo apt-get update`
    
    `sudo apt-get upgrade -y`
    
    `sudo apt-get installl lamp-server^`

This will install Apache2, MySQL, and PHP for you.  When prompted, enter your desired MySQL root user password, then press the Tab key, to highlight 'OK', then press enter.  Repeat when prompted. 

### Install NodeJS and NPM (instructions for Ubuntu based distro)

1. In your terminal window:

    `sudo apt-get install nodejs && npm`

### Install Git (instructions for Ubuntu based distro)

1. In your terminal window

    `sudo apt-get install git`

### Clone the Repository from Git to your machine.

1. cd (change directory) into the web server root directory we installed earlier.

    `cd /var/www`

Note: Some Ubuntu installs have an html folder under /var/www as the root directory. When you get to /var/www, do

    ls

If you see an html folder in this location, then additionally cd into it. 

    cd html

or with the full path

    cd /var/www/html

2. Clone the GitHub repository into your folder.

    `sudo git clone https://github.com/LBBLUG/BASTAS.git`

This will pull down all of the files from the GitHub repo into a folder named BASTAS.

3. move all files from BASTAS to the /var/www/html folder. 

    `sudo mv ./* /var/www/html/`

4. If you now cd to /var/www/html, you should be able to run the ls command and see the files in the folder.

    `cd /var/www/html`

    `ls`

Insure there is a file called package.json in this directory.

### Install NodeJS decencies and libraries

1. We will use NPM for this.

    `sudo npm install`

This should complete with no errors.  If you get errors, you may need to install NodeJS-legacy and NodeGyp separately, then re-run the npm install. 

Optional if needed:

    sudo apt-get install nodejs-legacy

    sudo npm install -g node-gyp

    sudo npm install

Once this install completes, restart your apache web server, and you should be able to start the Web application setup in your browser. 

    sudo service apache2 restart

Once restarted browse to http://localhost/Install.html and enter the information following the wizard.

The Installation will guide you through setting up the Database.  It will create the database, tables, stored procedures, and configuration files needed. When it's finished, click Next. 

Enter the information for the main administrator of the application.  This will create an administrator will full access and control.  

Currently the admin is created, but functionality of multiple users is still in development.