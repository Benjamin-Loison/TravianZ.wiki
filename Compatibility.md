- trying with Ubuntu 20.04.06 LTS apt installed: apache2 2.4.41, php 7.4.3 and mysql 8.0.34: it works - as had issues in Mint VM, the path to production I'm trying is: Ubuntu 22 (22.04.3 LTS, apache2 2.4.52, php 8.1 and mysql 8.0.34 ![image](https://github.com/Benjamin-Loison/Travian-blockchained/assets/12752145/08211fd7-ac77-4832-993d-9de2366edb61)), Debian bookworm if success otherwise Debian bullseye (apache2 2.4.56-1, php 7.4.33 (`php7.4-mysql` instead of `php-mysqli`), default-mysql-server (instead of `mysql-server`) 1.0.7 (`mysql  Ver 15.1 Distrib 10.5.19-MariaDB`), `PHP Fatal error:  Uncaught Error: Call to a member function multi_query() on bool in /var/www/html/GameEngine/Database.php:7067\nStack trace:\n#0 /var/www/html/install/process.php(184): MYSQLi_DB->createDbStructure()\n#1 /var/www/html/install/process.php(22): Process->createStruc()\n#2 /var/www/html/install/process.php(224): Process->__construct()\n#3 {main}\n  thrown in /var/www/html/GameEngine/Database.php on line 7067, referer: http://localhost/install/index.php?s=2`) (and mention each package version at each stage).

Works fine with https://downloads.mysql.com/archives/community/ and `Operating System` `Debian Linux` and `OS Version` `Debian Linux 11 (x86, 64-bit)` from `Assuming MySQL issue` snapshot (thanks to `sudo apt install ./mysql-server_8.0.33-1debian11_amd64.deb ./mysql-community-server_8.0.33-1debian11_amd64.deb ./mysql-common_8.0.33-1debian11_amd64.deb ./mysql-client_8.0.33-1debian11_amd64.deb ./mysql-community-server-core_8.0.33-1debian11_amd64.deb ./mysql-community-client_8.0.33-1debian11_amd64.deb ./mysql-community-client-core_8.0.33-1debian11_amd64.deb ./mysql-community-client-plugins_8.0.33-1debian11_amd64.deb`). Now let's try to verify that up-to-date MySQL is also fine.

Let's try making it work on Debian by using MySQL instead of MariaDB. Then focus on the MySQL version. It also works with [up to date MySQL](https://dev.mysql.com/downloads/repo/apt/) (don't forget to `sudo apt update` before `sudo apt install mysql-server`). Let's now try with Debian bookworm. I now guess that PHP 8 will be the issue, as Ubuntu 22 was working with MySQL (and not MariaDB) with a version that is quite known to be working. If I'm right, then could look for mentions, commits, issues, pull requests, forks etc supporting PHP 8 (and other repositories having the PHP 8 tag). Current PHP versions are claimed, could verify/extend to some extent thanks to [this method](https://stackoverflow.com/a/31490289). Note that previous MySQL method only supports up to Debian bullseye and get even after *`update`*:

```
Some packages could not be installed. This may mean that you have
requested an impossible situation or if you are using the unstable
distribution that some required packages have not yet been created
or been moved out of Incoming.
The following information may help to resolve the situation:

The following packages have unmet dependencies:
 mysql-community-client : Depends: libssl1.1 (>= 1.1.1) but it is not installable
                          Depends: mysql-community-client-core (= 8.0.34-1debian11) but it is not going to be installed
 mysql-community-server-core : Depends: libssl1.1 (>= 1.1.1) but it is not installable
                               Recommends: mecab-ipadic-utf8 but it is not going to be installed
E: Unable to correct problems, you have held broken packages.
```

Maybe try instead to install PHP 7 on Ubuntu 22, as I confirm that it's MySQL and not MariaDB that is installed. If it works could consider [this answer](https://www.reddit.com/r/debian/comments/13rks4j/comment/jxq85uv). 8.0 works and I confirm that passing to 8.1 involves the `Error importing database. Check configuration.`. Note that bookworm has by default PHP 8.2. Let's try to verify my no MariaDB feeling, by using Bookworm using PHP 8.0. Well my feeling was wrong, now how to officially install PHP 8.0 on Bookworm and don't use a PPA/bash script? Can give a try to https://hub.docker.com/_/php/, as I haven't found much official stuff. Otherwise could consider compiling and installing PHP 8.0. The docker seems to be used for other dockers, not just using it from the host system.

So let's investigate https://www.php.net/downloads.php [It doesn't seem to be straightforward](https://www.php.net/manual/en/install.unix.apache2.php) ([higher level](https://www.php.net/install)). As I don't know how to find the apache logs, as `phpinfo` doesn't work, let's use an unofficial method until I find better (official or update the Travian source code). Note that this doesn't seem to involve any compatibility issue when will update.

Concerning updating the code to PHP 8, [this fork](https://github.com/Shadowss/TravianZ/compare/master...osztenkurden:TravianZ:master) looks interesting. Should analyze:
- [ ] https://github.com/2morales/TravianZ
- [ ] https://github.com/Shadowss/TravianZ/compare/master...iamcmnut:TravianZ:master
- [ ] https://github.com/torusblue129/TravianZ-Remastered
- [ ] https://github.com/Shadowss/TravianZ/compare/master...bram1000:TravianZ:master

Investigating with `phpinfo`.

```bash
sudo apt update && sudo apt upgrade -y && sudo apt dist-upgrade -y && sudo apt autoremove -y
# sudo apt install -y curl wget vim
# snapshot
sudo apt install -y apache2 php php-mysqli php-mbstring mysql-server git

cd /var/www/html/
sudo rm index.html
sudo mysql -u root
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'root';
# Debian: ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
exit

sudo git clone --depth 1 https://github.com/Shadowss/TravianZ .
sudo chown www-data:www-data -R .
sudo chmod -R 777 install/ GameEngine/
# sudo service apache2 restart
# In production put temporarily a passphrase on the folder not to have a random user initialize the Travian server
# http://localhost

# After installation
sudo rm -R install/
sudo chmod -R 755 GameEngine/
sudo chmod -R 777 GameEngine/Prevention/ GameEngine/Notes/ var/log/
# Protect folder /Admin with password protect directory (https://stackoverflow.com/a/55931353)
# This is useless as it requires the admin user passphrase, no?
```

Note that Oracle Cloud proposes in their `Always free` offer Ubuntu 20 VPS.
Also note that [only PHP 8.2 is still maintained currently](https://en.wikipedia.org/w/index.php?title=PHP&oldid=1174920324#Release_history), concerning [MySQL version 5.7 is still maintained](https://en.wikipedia.org/w/index.php?title=MySQL&oldid=1173157898#Release_history). Note that I haven't tested any setup with MariaDB instead of MySQL (where the setup works all else being equal). Concerning Ubuntu, [version 20.04 is still maintained](https://en.wikipedia.org/w/index.php?title=Ubuntu_version_history&oldid=1174911128#Table_of_versions). [Debian bullseye is still maintained](https://en.wikipedia.org/w/index.php?title=Debian_version_history&oldid=1173652125#Release_table) (note that I have chosen bullseye because it has PHP 7 natively but maybe it's not the most appropriate one.)

Note that I haven't much tried registering an account but may create one from the admin panel if there is an issue.