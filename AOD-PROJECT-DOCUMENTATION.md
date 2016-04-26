## INSTALLATION
WARNING: FIT IT creates daily backups so this shouldn't be necessary. If the site crashes, FIT IT should be able to restore from a backup.

FIT IT provides us with a server running Redhat and a basic LAMP stack. Log into the server using an SSH client, such as Putty, using the user name and password provided by FIT IT. The basic LAMP stack was missing a few PHP modules; though, FIT IT was informed of this, so a future installation ideally would not be missing these. If not, run the following command: 

`sudo yum install php-common php-gd php-mbstring php-mcrypt php-devel php-xml`

Omeka is installed on Redhat following the directions [here](http://omeka.org/codex/Install_on_Fedora). However, we do not need to begin at the first step because they have been completed by FIT IT when creating the server. Start by creating a new MYSQL database beginning with the step "login to MYSQL as root" in step 7.. Download the latest 2.* Omeka version (potential 3.* version may not be compatible with our theme) at [omeka.org](http://omeka.org) into /var/www/html/ and configure according to instructions.
