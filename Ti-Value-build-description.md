1.Prepare build environment:
ubuntu14.04 64-bit or ubuntu16.04 64-bit
2.Download code from Github [browser](https://github.com/HomeFourtune/Ti-Value)
tv_src is the source code directory.
3.Install g++ and qmake using the following command:
sudo apt-get install g++
sudo apt-get install qt4-qmake
4.Install below libraries using the following command:
   sudo apt-get install libboost-all-dev
sudo apt-get install libssl-dev
sudo apt-get install libminiupnpc-dev
5.Go to the source code directory: 
cd tv_src
If using ubuntu14.04 64-bit, executing the following command:
   cp lib_ubuntu1404/* lib/
If using ubuntu16.04 64-bit, executing the following command:
   cp lib_ubuntu1604/* lib/
6.Build it using the following commands:
1)qmake
This command, a file Makefile will have been generated in the tv_src directory.
2)make
Once the build has completed successfully, a usable installation tiValue will have been produced in the tv_src directory. 
