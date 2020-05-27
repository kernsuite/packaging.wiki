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


Create a ssh key pair:
```
$ ssh-key-gen
```

Now copy the key and paste it into [the deployment keys of the casacore data ](https://github.com/kernsuite-debian/casacore-data/settings/keys)repo. Don't forget to add write access:
```
cat ~/.ssh/id_rsa.pub 
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQC8EI/x7nLFfsJZfbMdHJJEAXYiwi74AoFj/K/BKmFocb8iztfOQfKp5FVyw+EAj0GfUELp+jEX7vLrjfV0ybyWeutYiK+rcEgSRu74Sd2gHmmWLuY97J778qDBnkcullFg+pNrt2mewxW04lkejEHg7GWdjuT0RCnXPik2e1wwGV5l8Af70MCFyyzlZ9xBz8rs2kPaAKw/kFpveiOYkmVdYtDdHIN9WeqfOEAvGVMLYq8EQ2OgxtUeKApBcAXtRhDRVT9lO6TFzqKNSDlWxfUyNbfltYWaKjVQ8qmdNyhZKM8cdjXIZmzBwxdFJXmGw5ogXpXWl8wRsLpopIG5jru81hDvnPdF+VF9/3YOR2GvMnD2/Dx4tD0LHwtvCcK+bO/N9nyA7O1YpkqmZWAaYxcIrOOwOjWiKZiRiR0lINVnHMncf9ifdevuXMsM16D97FgwAr0Z8QyBTrltG1kVj23PnTAOGwVgiy98ftDcSEjV1ABOSGdiJXZlatDJd32ngiM= gijs@gijs-artica
```

Now you are all set! try out the update script in the casacore-data debian folder:
```
$ cd casacore-data
$ debian/update
```

If everything is correctly setup up a shiny new casacore-data will be uploaded ot all kern archives.