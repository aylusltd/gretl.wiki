Installation differs between platforms:

Windows
-------

On Windows just [download from here] and press a double-click on the
executable.

Linux
-----

On the rpm-based Distros you may install one of the packages from [here]

On Debian and Ubuntu Gnu/Linux you have:

1\. you may simply write in the terminal with the root privileges

`
apt-get install gretl
`

Usually there is an up-to-date version there, but also you may compile
the newest version from the source in [the tarball][here]

When installing from the binary package your system should have the
following programs on the board: [dependencies] When compiling from the
source there are some more dependencies.

2.If you are running Debian or \*buntu, it is strongly suggested to use
a package manager like aptitude or synaptic to download and install
packages.

You should be able to do this by adding a line to your
/etc/apt/sources.list like this: `
deb http://ftp.de.debian.org/debian sid main 
` then in terminal ` 
apt-get build-dep gretl 
`

and ` 
sudo apt-get install gretl 
`

3\. Download the Windows package and install it with Wine.

Mac OS X
--------

On Mac OS X, at first you need to install the [GTK+ Framework for OS X]
(or [alternate download]), then just open the [Gretl.dmg] image and copy
Gretl.app file to your Applications folder.

FreeBSD
-------

Also a port in the FreeBSD system is [available]

Cygwin
------

1.  Install all the dependencies with setup.exe, except install GTK3.
2.  Also install xinit for X11 Server.
3.  Also install pkg-config.
4.  Restart the shell because LAPACK requires things set in the
    environment and are only picked up upon login.
5.  Download & install gtksourceview manually because there is no Cygwin
    module for that.
    1.  wget
        <http://ftp.acc.umu.se/pub/gnome/sources/gtksourceview/3.3/gtksourceview-3.3.4.tar.xz>
    2.  xzcat gtksourceview-3.3.4.tar.xz | tar -xvf -
    3.  cd gtksourceview-3.3.4
    4.  configure
    5.  make
    6.  make install
    7.  Set PKG\_CONFIG\_PATH because gtksourceview installs into a
        different location.\
        export PKG\_CONFIG\_PATH=/usr/local/lib/pkgconfig

6.  Download gretl\
    wget <http://prdownloads.sourceforge.net/gretl/gretl-1.9.7.tar.bz2>
7.  bzcat gretl-1.9.7.tar.bz2 | tar -xvf -
8.  cd gretl-1.9.7
9.  Set a special flag for Cygwin because the configure script doesn't
    work\
    export LDFLAGS=-no-undefined
10. Run configure with special options, again because the configure
    script doesn't work\
    configure --enable-static --enable-shared --enable-gtk3
11. If you have an older computer without SSE2 instructions, then edit
    all the Makefiles with SSE2 option and comment them out. Once again
    the configure script is

  [download from here]: http://gretl.sourceforge.net/win32/
  [here]: http://gretl.sourceforge.net/#dl
  [dependencies]: http://gretl.sourceforge.net/depend.html
  [GTK+ Framework for OS X]: http://r.research.att.com/gtk2-framework.dmg
  [alternate download]: http://ricardo.ecn.wfu.edu/pub/gretl/gtk2-framework.dmg
  [Gretl.dmg]: http://gretl.sourceforge.net/osx.html
  [available]: http://www.freebsd.org/cgi/ports.cgi?query=gretl&stype=all