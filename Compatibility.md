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