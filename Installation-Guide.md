How to install a local copy of johnDo and help us develop it! Note that local installations from git are NOT intended for users; rather, once johnDo has progressed a bit, we will host it as a SAAS on AWS or Digitalocean. In addition, we will host an unstable/development version. Installing johnDo yourself is recommended for development/forking purposes only. Please see the LICENSE (Mozilla Public License 2.0) as well.

## Software requirements

- Linux
- Apache/HTTPD
- PHP 5+ (git-current)
- PHP 7+ (fix_code_quality branch)
- MySQL/Mariadb

## Setting up a development environment and server

johnDo uses PHP, so LAMP is the preferred server (as above)

If you're on MacOS, check out [this](https://jason.pureconcepts.net/2016/09/install-apache-php-mysql-mac-os-x-sierra/) guide. Linux users (like me) should just search for a guide pertaining to their specific distro, and Windows users should download a real operating system. Just kidding; check out [this](https://en.wikipedia.org/wiki/XAMPP).

# Installing johnDo

Make sure git is installed on your computer, then clone this repo to the webserver root (on Fedora Linux, it is /var/www/html). Then (DB)

# Setting Up johnDo

Copy and paste config-example.php into a new config.php file, where you will enter your DB password and username. **Do not remove config-example.php or .gitignore.**

# Development

Now just fork the repo and develop! You can test your contributions by going to johnDo's address on your webserver, probably http://localhost/johndo.

# Conclusion

Thanks for helping us make johnDo better for everyone!