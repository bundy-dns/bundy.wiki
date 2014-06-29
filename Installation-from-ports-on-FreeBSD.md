thanks to Mathieu Arnold, there is a port for Bundy in the FreeBSD port-tree.

The steps below have been tested on FreeBSD 10p6 (amd64):

1. installing the ports tree, or update an already installed ports-tree

  # install the ports tree
  shell> portsnap fetch extract

  # update the ports tree
  shell> portsnap fetch update

1. Install Bundy and all dependencies (boost, botan, log4c++, sqlite ...)

   shell> cd /usr/ports/dns/bundy
   shell> make install