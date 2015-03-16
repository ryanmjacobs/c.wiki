If you want to keep it simple, you can always just use:
```bash
wget https://raw.githubusercontent.com/ryanmjacobs/c/master/c -O /usr/bin/c
```
Otherwise if you want to use the install script, read below:

# Overview

This is a quick installation script which does not depend on anything but `bash` & `curl`. This can either be downloaded and executed locally, or run remotely.

## Download

The latest version can always be found at the following URLs:

* https://strcpy.net/install-c.sh
* https://gist.github.com/ellzey/c92b7273325fb210bf13 

## Local Usage

````bash
export INSTALL_PREFIX=~/bin
./install-c.sh inst         # to install
./install-c.sh uninst       # to uninstall
./install-c.sh help         # general help
./install-c.sh about        # about ... stuff.
```

![Local Install SS](http://i.imgur.com/kY6BDnJ.png)

## Remote Installation

As stated previously, this script can be run independently, only `curl` is needed.

```
curl -s https://strcpy.net/install-c.sh | INSTALL_PREFIX=~/bin bash /dev/stdin inst
```

or

```
export INSTALL_PREFIX=~/bin
curl -s https://gist.githubusercontent.com/ellzey/c92b7273325fb210bf13/raw/4a448404c5ff32ecb5b8ef3b3b809cd63ca9d17b/install-c.sh | bash /dev/stdin inst
```

![Remote Install SS](http://i.imgur.com/4bO9w2v.png)

This allows for easy installs on your development servers (_note_: `./devservers` is a just a file with a list of hosts).

```bash
for devserver in `cat ./devservers`; 
do 
  ssh $devserver "curl https://strcpy.net/install-c.sh | INSTALL_PREFIX=~/bin bash /dev/stdin uninst";
  ssh $devserver "curl https://strcpy.net/install-c.sh | INSTALL_PREFIX=~/bin bash /dev/stdin inst";
done
```