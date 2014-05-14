#  Installation instructions for Debian Linux

The following description applies to Bundy 1.2.0 version installed on "Stable" Debian 7.0 GNU/Linux, codenamed "Wheezy".

## Install necessary dependencies.

All required dependencies are available as Debian packages, so their installation is easy: 

    $ sudo apt-get install g++ python3 python3-dev python3.2 python3.2-dev 
    $ sudo apt-get libbotan1.10-dev libbz2-dev libgmp3-dev bzip2 make libboost-dev pkg-config
    $ sudo apt-get libsqlite3-dev sqlite3  liblog4cplus-dev python-setproctitle
 
## Bundy Compilation and installation

Once those steps are completed, you should be ready for Bundy compilation and installation:
 
    $ tar zxvf bind10-1.0.0.tar.gz
    $ cd bind10-1.0.0/
    $ ./configure 
    $ make
    $ sudo make install
    $ sudo ldconfig -v

