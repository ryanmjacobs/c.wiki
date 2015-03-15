# Overview

This is a quick installation script which does not depend on anything but `bash` & `curl`. This can either be downloaded and executed locally, or run remotely.

## Download

The latest version can always be found at the following URLs:

* https://strcpy.net/install-c.sh
* https://gist.github.com/ellzey/c92b7273325fb210bf13 

## Local Usage

```bash
cat install-c.sh | INSTALL_PREFIX=/home/mthomas/bin/ bash /dev/stdin inst
cat install-c.sh | INSTALL_PREFIX=/home/mthomas/bin/ bash /dev/stdin uninst
cat install-c.sh | INSTALL_PREFIX=/home/mthomas/bin/ bash /dev/stdin help
cat install-c.sh | INSTALL_PREFIX=/home/mthomas/bin/ bash /dev/stdin about
```

is the same as

````bash
INSTALL_PREFIX=/home/mthomas/bin/ ./install-c.sh inst
INSTALL_PREFIX=/home/mthomas/bin/ ./install-c.sh uninst
INSTALL_PREFIX=/home/mthomas/bin/ ./install-c.sh help
INSTALL_PREFIX=/home/mthomas/bin/ ./install-c.sh about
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