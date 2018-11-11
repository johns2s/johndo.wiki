How to install a local copy of johnDo and help us develop it! Note that local installations from git are NOT intended for users; rather, if we want to make johnDo available to the general public in the future, we will host it as a SAAS on AWS or Digitalocean. Please see the LICENSE (Mozilla Public License 2.0) as well.

**AGAIN: YOU DO NOT WANT TO INSTALL JOHNDO. IT RELIES ON SOME THIRD-PARTY ACOUNTS TO WORK. THEREFORE IT ONLY WORKS ON OUR DEDICATED INSTANCE. ONLY FOR DEVELOPMENT PURPOSES.**

## Software requirements

- Linux
- Apache/HTTPD
- PHP 7+
- MySQL/Mariadb

## Setting up a development environment and server

johnDo uses PHP, so LAMP is the preferred server (as above)

If you're on MacOS, check out [this](https://jason.pureconcepts.net/2016/09/install-apache-php-mysql-mac-os-x-sierra/) guide. Linux users (like me) should just search for a guide pertaining to their specific distro, and Windows users should download a real operating system. Just kidding; check out [this](https://en.wikipedia.org/wiki/XAMPP).

# Installing johnDo

Make sure git is installed on your computer, then clone this repo (or download the source of one of our stable-ish [releases](https://github.com/johns2s/johndo/releases)) to the webserver root (for the purposes of this guide, we will assume you are cloning the repo to (webserverRoot)/johndo (on Fedora Linux, the webserver root is /var/www/html). Then make the DB by logging into MySQL or PHPMyAdmin and entering the following:

    CREATE DATABASE johndo; USE johndo;
    CREATE TABLE users (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, email TEXT, password TEXT) character set utf8;
    CREATE TABLE tasks (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, template INT, title TEXT, more TEXT, startDate TEXT, date TEXT, endDate TEXT, freq TEXT, user TEXT) character set utf8;
    CREATE TABLE settings (id INT NOT NULL AUTO_INCREMENT PRIMARY KEY, fuzzyDates TEXT, user TEXT) character set utf8;

# Setting Up johnDo

Copy and paste config-example.php into a new config.php file, where you will enter your DB password and username. **Do not remove config-example.php or .gitignore.**

# Development

Now just fork the repo and develop! You can test your contributions by going to johnDo's address on your webserver, probably http://localhost/johndo.

# Conclusion

Thanks for helping us make johnDo better for everyone!