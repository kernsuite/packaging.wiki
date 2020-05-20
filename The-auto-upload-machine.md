Somewhere in a galaxy far far away lives an amazon small instance that uploads casacore data packages. On this machine, an administrator typed the commands below to bring the machine in the state it was meant to be.

First, make a packaging group:

```
$  sudo addgroup packaging
```
Add the packagers to this group:

```
$ sudo adduser gijs packaging
$ sudo adduser athanaseus packaging
```

Now install the required Debian packages:

```
$  sudo apt install git git-buildpackage debhelper
```

Make a home for the packaging action:
```
$ sudo mkdir /packaging
$ sudo chgrp packaging /packaging
$ sudo chmod g+w /packaging
$ cd /packaging
```

Updating casacore-data is a bit needy, since it needs to access an FTP server, which seems to be a broken procedure with the Debian devscripts in Ubuntu 18.04. Let's upgrade it to 2.18.11. We can't go to a higher version due to compatibility issues:

```
$ sudo apt install debhelper-compat dh-python docbook-xsl dpkg-dev  faketime help2man \
    libfile-desktopentry-perl libgitlab-api-v4-perl libstring-shellquote-perl \
    libtest-output-perl mozilla-devscripts perltidy pkg-config po4a pylint pylint3 python3-all \
    python3-flake8 python3-pyftpdlib python3-setuptools shunit2 subversion xsltproc zip
$ git clone  https://salsa.debian.org/debian/devscripts.git
$ cd devscripts
$ git checkout v2.18.11 -b bionic
$ dpkg-buildpackage
```

Now pull in the casacore data repository:
```
$ cd /packaging
$ https://github.com/kernsuite-debian/casacore-data
$ cd /packaging/casacore-data
```

Copy the KERN public and secret key from your ultra-secure storage to the machine and import them:
```
$ gpg --import *.key
```