### Filesystem management

jor1k uses its own filesystem which is fully implemented in Javascript. It is especially optimized for this kind of emulator and can be described as a tmpfs filesystem with simple network and compression capabilities. It does only need a http server in order to work.

An example of the structure of the filesystem on the server can be found under https://github.com/s-macke/jor1k-sysroot . The filesystem is saved in an xml file, which links to the compressed files in a folder structure.

The tool to create this filesystem can be found in the `utils` folder together with a bash script with an example to create the filesystem.

A fast way to merge files into the filesystem is a list of .tar.bz2 files which must be given in the `lazyloadimages` parameter. For an example take a look in index.html file.


### Packages installed
```
wayland
libdrm
mtdev
eudev
libxkbcommon
weston
xsetroot
curl
fltk
dillo
toppler
mplayer
frontier
alsa-utils
ltrace
htop
libevdev
libinput
compilepackages
autoconf
vim
git
file
screen
aalib
bb
libevent
libevent-dev
automake
m4
perl
ruby
php
flisp
python
tcl
tmux
mikmod
```
