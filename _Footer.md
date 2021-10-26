**The source code:**

git clone https://github.com/osTicket/osTicket.git

**Customizations**

Under root/var/www/html mostly...

* Logo  <br>/var/www/html/scp/images/ost-logo.png  <br>395x132 px
* Favicons  <br>/var/www/html/images/favicon.png
* and so on

**Plugins**

The CAS plugin is taken from https://github.com/devinsolutions/osTicket-plugins

To build it:

`sudo  apt-get install php-cli`  <br>
`sudo apt-get install php-curl`  <br>
`cd plugins`  <br>
`php -dphar.readonly=0 make.php build ./auth-cas`  <br>

**CAS Plugin documentation**

http://kevinoconnor7.github.io/code/2015/03/29/jasig-cas-for-osticket/

https://github.com/kevinoconnor7/osTicket-auth-cas/
