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

Now pull in the casacore data repository:
```
$ https://github.com/kernsuite-debian/casacore-data
$ cd /packaging/casacore-data