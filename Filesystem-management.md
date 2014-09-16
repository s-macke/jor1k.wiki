### Filesystem management

jor1k uses its own filesystem which is fully implemented in Javascript. It is especially optimized for this kind of emulator and can be described as a tmpfs filesystem with simple network and compression capabilities. It does only need a http server in order to work.

An example of the structure of the filesystem on the server can be found under https://github.com/s-macke/jor1k-sysroot
The filesystem structure is saved in an xml file, which links to the compressed files in a folder structure.

Currently the tool to create this filesystem can be found under http://www.jor1k.com/or1k-toolchain.tar.bz2
in the path patches/fs2xml.c

I will put it to a more prominent position once the tool is out of the alpha stage.
