1. 1.Prepare build environment:
1. ubuntu14.04 64-bit or ubuntu16.04 64-bit
1. 2.Download code from Github https://github.com/HomeFourtune/Ti-Value1. 
1. tv_src is the source code directory.
1. 3.Install g++ and qmake using the following command:
1. sudo apt-get install g++
1. sudo apt-get install qt4-qmake
1. 4.Install below libraries using the following command:
1.    sudo apt-get install libboost-all-dev
1. sudo apt-get install libssl-dev
1. sudo apt-get install libminiupnpc-dev
1. 5.Go to the source code directory: 
1. cd tv_src
1. If using ubuntu14.04 64-bit, executing the following command:
1.    cp lib_ubuntu1404/* lib/
1. If using ubuntu16.04 64-bit, executing the following command:
1.    cp lib_ubuntu1604/* lib/
1. 6.Build it using the following commands:
1. 1)qmake
1. This command, a file Makefile will have been generated in the tv_src directory.
1. 2)make
1. Once the build has completed successfully, a usable installation tiValue will have been produced in the tv_src directory. 