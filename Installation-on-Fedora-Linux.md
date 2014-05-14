# Installation on Fedora release 20 (Heisenbug)

tested 2014-05-14 by Carsten

Install your typical build dependencies, the C++ compiler, automake, libtool, git, etc.

Install additional packages as root:

    # yum install boost-devel botan-devel gtest-devel lcov python3-devel sqlite-devel log4cplus-devel

We are now ready to get and compile BIND 10:

    # git clone https://github.com/bundy-dns/bundy.git
    # cd bundy
    # autoreconf -i   # this tool is provided by automake package. it generates the configure script.
    # ./configure --prefix=/opt/bundy --with-log4cplus=/usr --with-gtest=/usr
    # make
    # make check      # run the unit tests
    # sudo make install    # this installs BIND 10 in /opt/bundy

At the end of these steps, BIND10 should be installed in /opt/bundy.

