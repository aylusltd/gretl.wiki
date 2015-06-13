Installation differs between platforms:

== Windows ==
On Windows just [http://gretl.sourceforge.net/win32/ download from here]  and press a double-click on the executable.

== Linux ==
On the rpm-based Distros you may install one of the packages from [http://gretl.sourceforge.net/#dl here]

On Debian and Ubuntu Gnu/Linux you have:

1. you may simply write in the terminal with the root privileges

<code>
apt-get install gretl
</code>

Usually there is an up-to-date version there, but also you may compile the newest version from the source in [http://gretl.sourceforge.net/#dl the tarball]

When installing from the binary package your system should have the following programs on the board:
[http://gretl.sourceforge.net/depend.html dependencies]
When compiling from the source there are some more dependencies.

2.If you are running Debian or *buntu, it is strongly suggested to use a package manager like aptitude or synaptic to download and install packages.

You should be able to do this by adding a line to your /etc/apt/sources.list like this:
<code>
deb http://ftp.de.debian.org/debian sid main 
</code>
then in terminal 
<code> 
apt-get build-dep gretl 
</code>

and 
<code> 
sudo apt-get install gretl 
</code>

3. Download the Windows package and install it with Wine.

== Mac OS X ==

On Mac OS X, at first you need to install the [http://r.research.att.com/gtk2-framework.dmg GTK+ Framework for OS X] (or [http://ricardo.ecn.wfu.edu/pub/gretl/gtk2-framework.dmg alternate download]), then just open the [http://gretl.sourceforge.net/osx.html Gretl.dmg] image and copy Gretl.app file to your Applications folder.

==FreeBSD==
Also a port in the FreeBSD system is [http://www.freebsd.org/cgi/ports.cgi?query=gretl&stype=all available]

==Cygwin==
# Install all the dependencies with setup.exe, except install GTK3. 
# Also install xinit for X11 Server.
# Also install pkg-config.
# Restart the shell because LAPACK requires things set in the environment and are only picked up upon login. 
# Download & install gtksourceview manually because there is no Cygwin module for that. 
## wget http://ftp.acc.umu.se/pub/gnome/sources/gtksourceview/3.3/gtksourceview-3.3.4.tar.xz 
## xzcat gtksourceview-3.3.4.tar.xz | tar -xvf - 
## cd gtksourceview-3.3.4 
## configure 
## make 
## make install 
## Set PKG_CONFIG_PATH because gtksourceview installs into a different location.<br>export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig
# Download gretl<br>wget http://prdownloads.sourceforge.net/gretl/gretl-1.9.7.tar.bz2 
# bzcat gretl-1.9.7.tar.bz2 | tar -xvf - 
# cd gretl-1.9.7 
# Set a special flag for Cygwin because the configure script doesn't work<br>export LDFLAGS=-no-undefined 
# Run configure with special options, again because the configure script doesn't work<br>configure --enable-static --enable-shared --enable-gtk3 
# If you have an older computer without SSE2 instructions, then edit all the Makefiles with SSE2 option and comment them out. Once again the configure script is broken.<br>find . -name Makefile | xargs grep -i sse2 
# Now run 'make' and 'make install'. 
# Set your display to run X programs<br>export DISPLAY=:0.0 
# Run 'startxwin'
# Run 'gretl'